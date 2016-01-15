``# Descrição detalhada. 

Esta wiki da uma breve descrição de como fazer uma extensão para o ponto de extensão chamado InspectorAction.


InspectorAction é um ponto de extensão que possibilita para com que os utilizadores consigam ligar a algumas das funcionalidades do plugin inspector. O InspectorAction pode ser ligado para fazer acções no diagrama dos bundles.

É obrigatório o uso da interface IAction para ligar ao ponto de extensão.

Quando um utilizador faz uma selecção no diagrama dos bundles, o plugin é responsável por enviar a widget seleccionada a todas as extensões. O utilizador só pode seleccionar dois tipos de widget, o GraphNode e o GraphConnection. Quando a seleção for um node(GraphNode) e se esse node tiver associado um bundle que está instalado esse bundle também é enviado para as extensões. O objetivo é possibilitar todo o tipo de ações possiveis com esses três objetos: Bundle, GraphConnection e GraphNode.

O action composite é um objeto da class Composite, aonde podemos colocar os botões que representam as ações como: rename, stop, make invisible, etc..  

Para testar o ponto de extensão faça o clone e verifica o projecto plugin test.
 
# The graph and the composite to extent

![](https://github.com/jpcmt/pa2015-inspector/blob/master/pa.iscde.inspector/images/inspector.png)


# The Hello world


`package test;

import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

import org.eclipse.swt.SWT;
import org.eclipse.swt.events.SelectionEvent;
import org.eclipse.swt.events.SelectionListener;
import org.eclipse.swt.layout.GridLayout;
import org.eclipse.swt.widgets.Button;
import org.eclipse.swt.widgets.Composite;
import org.eclipse.swt.widgets.Display;
import org.eclipse.zest.core.widgets.GraphItem;

import pa.iscde.inspector.extensibility.IAction;
import pa.iscde.inspector.extensibility.IActionComponent;

public class TestAction  implements IAction{

	private Composite composite;
	private List<GraphItem> items = new ArrayList<GraphItem>();;
	private Button invisible;

	@Override
	public void actionComposite(Composite composite) {
		// get the composite
		composite.setLayout(new GridLayout(3, false));
		this.composite = composite;
		
	}

	@Override
	public void selectionChange(Collection<IActionComponent> items) {
		// clear the items selected before
		if(!this.items.isEmpty())
			this.items.clear();
		//dispose the buttons in last selection
		clearButtons();
		// When selection change
		
		if(!items.isEmpty()){
			// for every item selected
			for (IActionComponent iActionComponent : items) {
				this.items.add(iActionComponent.getGraphItem());

			}
			addTheInvisibleButton();
		}
		
	}

	private void clearButtons() {
		if(invisible != null){
			invisible.dispose();
		}
		
	}

	private void addTheInvisibleButton() {
		invisible = new Button(composite, SWT.BUTTON1);
		invisible.setText("invisible");
		// add the listener
		invisible.addSelectionListener(new SelectionListener() {
			
			@Override
			public void widgetSelected(SelectionEvent e) {
				// for every item 
				for (final GraphItem graphItem : items) {
					//make them invisible
					Display.getDefault().asyncExec(new Runnable() {
						public void run() {
							graphItem.setVisible(false);
						}
					});
				}
				
			}
			
			@Override
			public void widgetDefaultSelected(SelectionEvent e) {
				// TODO Auto-generated method stub
				
			}
		});
		composite.layout();
	}

}
`

The result 

Before push the invible button

![](https://github.com/jpcmt/pa2015-inspector/blob/master/pa.iscde.inspector/images/invisible1.png)

And after

![](https://github.com/jpcmt/pa2015-inspector/blob/master/pa.iscde.inspector/images/invisible2.png)