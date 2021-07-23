


# fuchsia_view library






    *[<Null safety>](https://dart.dev/null-safety)*



<p>Utilities for working with Scenic Views through Flutter.</p>


## Classes

##### [FocusState](../package-fuchsia_scenic_flutter_fuchsia_view/FocusState-class.md)



 


##### [FuchsiaView](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaView-class.md)



A widget that is replaced by content from another process. 


##### [FuchsiaViewConnection](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewConnection-class.md)



Defines a thin wrapper around <a href="../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController-class.md">FuchsiaViewController</a>. [...](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewConnection-class.md)


##### [FuchsiaViewController](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController-class.md)



A connection to a fuchsia view.  It can be used to construct a <a href="../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaView-class.md">FuchsiaView</a>
widget that will display the view's contents on their own layer. 


##### [FuchsiaViewsService](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService-class.md)



Defines a singleton <code>PlatformViewChannel</code> used to create and control
Fuchsia specific platform views. 









## Typedefs


    ##### [FuchsiaPointerEventsCallback](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaPointerEventsCallback.md) = Future&lt;void> Function([FuchsiaViewController](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController-class.md), dynamic)
    


    Defines a callback to receive pointer events for the embedded view.   
    




    ##### [FuchsiaViewConnectionCallback](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewConnectionCallback.md) = void Function([FuchsiaViewController](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController-class.md) connection)
    


    Defines a callback to receive view connected and disconnected event.   
    




    ##### [FuchsiaViewConnectionStateCallback](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewConnectionStateCallback.md) = void Function([FuchsiaViewController](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController-class.md) connection, bool? newState)
    


    Defines a callback to receive view state changed event.   
    









