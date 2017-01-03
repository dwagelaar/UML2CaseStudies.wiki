# Model Transformations for UML 2

Below you'll find an explanation for each of the model transformations based on the UML 2 meta-model. All transformations use an 'IN' and an 'OUT' UML2 model next to any specified models, except where specified differently.

## UML2Copy

This is a basic transformation that copies all UML2 model elements from the input model to the output model. It includes a condition that makes sure only the elements from the 'IN' model are copied.

UML2Copy.atl	Exhaustive copy of a UML2 model based on auto-generated, explicit copying rules for each meta-class. Does not copy stereotype applications.
Meta-models:	UML2 = UML2-by-URI built-in meta-model or UML2Profiles.ecore

## UML2ProfileCopy

This is a transformation that copies particular kinds of stereotype applications from the input model to the output model. It is not a stand-alone transformation, but is meant to be superimposed on top of the UML2Copy transformation. Note that it is possible to superimpose any number of transformations on top of eachother and this transformation is usually the last on the stack.

UML2ProfileCopy.atl	Exhaustive copy of particular stereotype applications based on auto-generated, explicit copying rules for each stereotype meta-class.
Meta-models:	UML2 = UML2Profiles.ecore
Superimposed on:	UML2Copy.atl
Note: The UML2Profiles.ecore meta-model is a special “wrapper” meta-model that imports the standard UML meta-model as well as all applicable UML profiles. UML profiles can be treated as Ecore meta-models, since they include EClass (meta-class) representations of each Stereotype.

## UML2Profiles

This transformation applies the Accessors profile, if necessary. It is not a stand-alone transformation, but is meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation.

UML2Profiles.atl	Applies all necessary profiles.
Meta-models:	UML2 = UML2Profiles.ecore
Models:	ACCESSORS = Accessors.profile.uml
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl

## UML2Accessors

This transformation introduces accessor methods (getters and setters) for all public properties and then converts those properties to private properties. It is not a stand-alone transformation, but is meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation.

UML2Accessors.atl	Introduces accessor operations for all public properties.
Meta-models:	UML2 = UML2Profiles.ecore
Models:	ACCESSORS = Accessors.profile.uml
UML2TYPES = PrimitiveTypes.uml
Libraries:	Strings = Strings.atl
UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl
Depends on:	UML2Profiles

## UML2Observer, UML2JavaObserver

These transformations implement the Observer profile. They introduce the infrastructure to implement the “Observer”, “Observable” and “subscribe” stereotypes. Any instances of “Observer” classes that have a “subscribe” association to an “Observable” class, will automatically be subscribed to the “Observable” instance that they are linked to. In addition, all setter operations of the “Observable” Class will be updated to do a notify as well. An “update” operation is introduced for each “Observer” class, which is configured to invoke any “onXYZChange” operations, where “XYZ” is the name of the property that is changed. They are not stand-alone transformations, but are meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation. There are two variants available:

UML2Observer.atl	Implements the Observer profile by introducing observer pattern infrastructure.
Meta-models:	UML2 = UML2Profiles.ecore
Models:	OBSERVER = Observer.uml
UML2TYPES = PrimitiveTypes.uml
Libraries:	Strings = Strings.atl
UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl
Depends on:	UML2Accessors
UML2JavaObserver.atl	Implements the Observer profile using the java.util.Observer API.
Meta-models:	UML2 = UML2Profiles.ecore
Models:	IMPLTYPES = JavaTypes.uml
UML2TYPES = PrimitiveTypes.uml
Libraries:	Strings = Strings.atl
UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl
Depends on:	UML2Accessors

## UML2AbstractFactory

This transformation implements the AbstractFactory profile. It is not a stand-alone transformation, but is meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation.

UML2AbstractFactory.atl	Implements the AbstractFactory profile.
Meta-models:	UML2 = UML2Profiles.ecore
Libraries:	UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl

## UML2Singleton

This transformation implements the Singleton profile. It is not a stand-alone transformation, but is meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation.

UML2Singleton.atl	Implements the Singleton profile.
Meta-models:	UML2 = UML2Profiles.ecore
Libraries:	UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl

## UML2Applet, UML2MIDlet

These transformations implement the Applet profile. They are not stand-alone transformations, but are meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation. There are two variants available:

UML2Applet.atl	Implements the Applet profile using a Java AWT Applet.
Meta-models:	UML2 = UML2Profiles.ecore
Models:	IMPLTYPES = JavaTypes.uml
Libraries:	UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl
UML2MIDlet.atl	Implements the Applet profile using a Java MIDP MIDlet.
Meta-models:	UML2 = UML2Profiles.ecore
Models:	MIDLET = MIDlet.uml
Libraries:	Strings = Strings.atl
UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl

## UML2AsyncMethods

This transformation implements the Async profile. It wraps the execution of all asynchronous operations in a thread. It is not a stand-alone transformation, but is meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation.

UML2AsyncMethods.atl	Implements the Async profile.
Meta-models:	UML2 = UML2Profiles.ecore
Libraries:	Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl

## UML2DataTypes

This transformation translates all UML2-specific data types to programming language types. As such, it must be applied after all transformations that introduce references to UML2-specific data types. It is not a stand-alone transformation, but is meant to be superimposed on top of the UML2Copy transformation and superimposed by the UML2ProfileCopy transformation.

UML2DataTypes.atl	Transforms all UML2-specific data types to programming language types.
Meta-models:	UML2 = UML2Profiles.ecore
Models:	IMPLTYPES = JavaTypes.uml (or any other model containing the primitive types needed by the Mappings library)
Libraries:	Strings = Strings.atl
UML2 = UML2.atl
Mappings = JavaMappings.atl (or other library implementing the same helpers)
Java = Java1.atl or Java2.atl (depending on desired datatype mapping and only when mapping to java)
Superimposed on:	UML2Copy.atl
Superimposed by:	UML2ProfileCopy.atl
Depends on:	All transformations that introduce references to UML2-specific data types

## UML2ToJava

This transformation generates Java code from a UML2 model. As such, it is applied after all UML2-to-UML2 refinement transformations. It requires a 'parameters' model that specifies the 'path' to write the code to. This 'parameters' model is an XML file that needs to be injected using AM3 Ant tasks.

UML2ToJava.atl	Generates Java code from a UML2 model.
Meta-models:	UML2 = UML2Profiles.ecore
XML = XML.ecore
Models:	parameters = parameters.xml (this is an example 'parameters' model that must be injected using AM3 Ant tasks)
Libraries:	Strings = Strings.atl
UML2 = UML2.atl

## EModelCopyGenerator

This transformation generates an ATL transformation that copies models using the given Ecore meta-model. It has been used to generate parts of the UML2Copy and UML2ProfileCopy transformations. It requires a 'config.atl' library that specifies 'path', 'inclusionCondition' and 'useQualifiedName' helpers.

EModelCopyGenerator.atl	Generates an ATL transformation that copies models using the given Ecore meta-model.
Meta-models:	ECORE = Ecore-by-URI built-in meta-model or built-in #MOF meta-model
Models:	IN = UML.ecore (or any Ecore meta-model or UML2 profile you want to create copying rules for)
Libraries:	Config = Config.atl

## ConfigToBuildFile

This transformation generates an Ant 'build.xml' file from a configuration model. This 'build.xml' file is an Ant template that contains macros and targets for executing the 'UML2…' transformations according to the given configuration. The 'build.xml' file must be extracted using AM3 Ant tasks.

ConfigToBuildFile.atl	Generates a build.xml file from a Transformations.ecore config file.
Meta-models:	CFG = Transformations.ecore
XML = XML.ecore
Models:	IN = a configuration model such as config.ecore
OUT = the output 'build.xml' file
ConfigToParameters

This transformation generates a 'parameters.xml' file from a configuration model. This 'parameters.xml' file is used by the UML2ToJava transformation. The 'parameters.xml' file must be extracted using AM3 Ant tasks.

ConfigToParameters.atl	Generates a parameters.xml file from a Transformations.ecore config file.
Meta-models:	CFG = Transformations.ecore
XML = XML.ecore
Models:	IN = a configuration model such as config.ecore
OUT = the output 'parameters.xml' file
