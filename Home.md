Welcome to the MVVM-Architecture wiki!

Martin Fowler came up with the idea of organizing the presentation layer's logic. He called it, Presentation Model. You can read about it more here, https://martinfowler.com/eaaDev/OrganizingPresentations.html#runningExample.

MVVM is just an extension of that same Presentation Model. It brings forward an interesting component "binder". Purpose of this binder component is to bind the presentation model with view.

Control flow diagram of MVVM 
![](https://github.com/MohdIrfan12/MVVM-Architecture/blob/master/mvvm%20spec.png)

This project is influenced by concepts Vasiliy Zukanov talks about in his android architecture course. Thought he modeled his architecture around MVC, This is my attempt to model the same concepts around MVVM. From my perspective android activities, fragments, adapters are best suitable for MVVM's binders component.