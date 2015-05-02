# Get started with MVP4J
## Installation
To integrate MVP4J to your project you need to add the latest jar of
Before we start you must add the latest jar of mvp4j to your project :
* Swing Application : mvp4j-api-x.x.jar and mvp4j-impl-swing-x.x.jar
* GWT Application : mvp4j-api-x.x.jar and mvp4j-impl-gwt-x.x.jar ( comming soon )

## Define the entry point
We must get the appController object using the factory AppControllerReflectFactory.getAppControllerInstance ()

< public class Launch {

        public static void main(String[] args) {

                        
         ClientView view = new ClientView();
         ClientModel model = new ClientModel();
         ClientPresenter presenter = new ClientPresenter(view, model);
                
         view.setVisible(true);
                
                
        AppControllerReflect appController = AppControllerReflectFactory
                                .getAppControllerInstance();
        appController.bind(view, model, presenter);
                

      }
> 