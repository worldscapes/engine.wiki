**Command** is structure that contains name of action that should be executed and data needed for it.

They are used in layers so pure functions can describe side-effect that should be created after their execution. This way we still keep them pure.

_When needed commands can be further wrapped with events and passed to other layers._