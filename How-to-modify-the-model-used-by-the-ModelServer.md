# Coffee Editor - Model Server Model
The [Model Server](https://github.com/eclipse-emfcloud/emfcloud-modelserver) is using an [Ecore Model](https://www.eclipse.org/modeling/emf/) (for a tutorial on EMF see [here](https://eclipsesource.com/blogs/tutorials/emf-tutorial/)). for the data it handles.
## Example model used in the coffee editor
In the coffee example the [coffee maker model](https://github.com/eclipse-emfcloud/emfcloud-modelserver/blob/master/examples/org.eclipse.emfcloud.modelserver.coffee.model/src/main/resources/Coffee.ecore) is used.
## Adapt model
The model server is configured [here](https://github.com/eclipsesource/coffee-editor/blob/master/backend/plugins/com.eclipsesource.coffee.modelserver/src/main/com/eclipsesource/coffee/modelserver/CoffeePackageConfiguration.java).
This file defines the nsuri to be used, the file extensions to handle and registers the model.
To use your own model you also need to adapt the pom so that the bundle with your model is used instead of the coffee model (see [here](https://github.com/eclipsesource/coffee-editor/blob/9b8115e504bfa522ba5e88877bb2df485b6904b7/backend/plugins/com.eclipsesource.coffee.modelserver/pom.xml#L33-L37)).
If you adapt the model make sure to replace it in **all** pom.xmls as otherwise other components like GLSP might be broken.
