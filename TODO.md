Welcome to the pendulum TodoList

* Documentation :
  * write examples
  * comment surf / depth
  * other comments

* API
  * output takes a callback triggered when they are emited
  * input takes a call which triggers the machine or
  better which update the signal value and presence
  So the presence must not be reset each beggining of a step ? (maybe at the end ?)

* Language
  * add first class machines (necessary)
  * maintain signals values or presence informations between steps
  * gathering operators at signal definitions (several emission of the same signal at the same instant
  * `pre`
  * n-ary parallel operator and/or gathering (at signals definition)
* DOM
  * try setTimeout and requestAnimationFrames as global clocks