**Command** is structure that contains name of action that should be executed and data needed for it.

They are used in layers so pure functions can describe side-effect that should be created after their execution. This way we still keep them pure.

Sometimes commands can depend on handler execution result of other command. In this case handler should generate more commands using result.

_When needed commands can be further wrapped with events and passed to other layers._ 

Since commands can be passed to client (to optimize change detection in simulation layer), they should not be checked by class and should have type field.