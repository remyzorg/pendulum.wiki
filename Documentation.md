# Pendulum's syntax

## Concrete syntax of the extension

Pendulum's keywords are based on Esterel's keywords

```

sname := <ocaml-expr-ident>
label := <ocaml-expr-ident>

sstatement :=
  | nothing
  | pause
  | emit <sname> <ocaml-expr>
  | present <presence_test_expr> <statement> <statement>
  | loop <statement>
  | <statement> || <statement>
  | <statement> ; <statement>
  | signal <sname> <ocaml-expr> <statement>
  | trap <label> <statement>
  | exit <label>
  | suspend <presence_test_expr> <statement>
  | (atom | !) <ocaml-expr>
  | present <presence_test_expr> <statement> (* not kernel *)

inout_decls :=
  | input sname `;` 
  | input sname `;` inout_decls

presence_test_expr :=
  | <sname> [& <ocaml-expr>]
  | <sname>##<sname> [& <ocaml-expr>]

program := inout_decls statement

```

### Statements

```
nothing
```
Does nothing.

---

```
pause
```
Stops and wait for the next instant.


---
```
emit <sname> <ocaml-expr>
```
Sets the signal `<sname>` present for this instant in the environnement and
assigns it the given OCaml value

---
```
present <presence_test_expr> <statement> <statement>
```

Runs the first `<statement>` if the signal `<sname>` otherwise.

---
```
loop <statement>
```
Re-runs `<statement>` when it stops for ever. 


---
```
<statement> || <statement>
```
Runs the two statements in parallele. Ends when the both end.


---
```
<statement> ; <statement>
```
Runs the first `<statement>` and then the second at the same instant the first ends.


---
```
signal <sname> <ocaml-expr> <statement>
```
Defines `sname` as a local signal with the given initial value in the `<statement>`


---
```
trap <label> <statement>
```
Jump at the end if `<statement>` runs `exit <label>`


---
```
exit <label>
```
See previous entry.


---
```
suspend <presence_test_expr> <statement>
```
Pauses `<statement>` each instants `<sname>` is present.


---
```
atom <ocaml-expr> or !<ocaml-expr>
```
Runs the given instantaneous OCaml expression (seen as a side effet).


---
```
present <presence_test_expr> <statement>
```
Same as `present <sname> <statement> nothing`

### Presence test expressions

```
presence_test_expr :=
  | <sname> [& <ocaml-expr>]
  | <sname>##<sname> [& <ocaml-expr>]
```

You can add a guard to a presence test with the operator `&`

## Syntax's precedence rules

The syntax's precedence rules follow those of OCaml corresponding expressions :
* keywords have the function call precedence. example : 
```ocaml
loop
  atom
    print_string "hello";
  pause
```
is incorrect. The statement inside `loop `must be parenthezised with `begin...end` or `(...)` and
so does the `atom`
```ocaml
loop begin
  atom (print_string "hello");
  pause
end 
```

* `||` and `;` has the same precedence than in OCaml, particularly :
 * Both are weaker than function calls so `loop pause || loop pause` and `loop pause ; loop pause` are syntactically corrects and do what you expect
 * `;` is weaker than `||` so :
```ocaml
loop
  pause
|| 
atom (print_string "hello");
pause

```
is equivalent to
```ocaml
(
  (loop pause)
  ||
  (atom (print_string "hello"))
)
;
(
  pause
)

```

# Pendulum's API

## The syntax extension code entry

The syntax extension in called from OCaml code by tagging a `let` with `%sync`

```ocaml
let%sync my_machine = (* pendulum program *)

```

`my_machine` is now a function with one parameters corresponding to a tuple of
initial values for inputs arguments. 
```ocaml
let (* ... *), step = my_machine ( ... )
```

Calling `my_machine ( ... )` will create one particular instantiation
of this reactive program description, represented by a couple of two values :

* first one is the tuple of setters of inputs arguments : 
* the second one is the *step*  (*moving forward* or *run*) function which executes one
  instant of the reactive program instatiation.

## Quick example

```ocaml

open Pendulum
open Machine

let%sync hw_loop =
  loop begin
    atom (print_string "Hello world\n");
    pause
  end
```

defines a reactive program which is printing a string and waiting for the next instant, and so on.
Now I want to execute it :

```ocaml
let () = 
  let step = hw_loop () in
  for i = 0 to 9 do
    ignore (step ())
  done
```

We get the `step` function from the instantiation (`hw_loop` has no params). Then we call it in a *for
loop* to trigger the instant 10 times.

Now you would like to add input signals to your machine. So you can give it
parameters at each instants. First, modify your reactive program this way, by
defining inputs signals :

```ocaml
let%sync hw_loop =
  input s1;
  input s2;

  (* ... *)
```

Then you must pass signal initial values to the instantiation call and get back
the setters functions for inputs :

```ocaml
let () =
  let (set_s1, set_s2), step = hw_loop ((), ()) in

  (* ... *)
```

You may want to play with your inputs in the reactive program. We use the reactive
statement `present` which tests if the signal has been emited (or set present
in the OCaml world) during this instant. If so, it executes the corresponding
alternative. As you can see, you only have to write one alternative is the
second does `nothing`.

```ocaml
let%sync hw_loop =
  input s1;
  input s2;
  loop begin
    present s1 
      (atom (print_string "Hello"));
    present s2 
      (atom (print_string "World\n"))
      (atom (print_string "\n"));
    pause
  end
```

And eventually call the `step` in the for loop :

```ocaml
let () = 
  let set_s1, set_s1, step = hw_loop ((), ()) in
  for i = 0 to 9 do
    if i mod 2 = then set_s1 ()    (* s1 is present only on even i *)
    else set_s2 ();                (* s2 is present only on odd i *)
    if i mod 5 = 0 then set_s1 (); (* if i is a multiple of 5 then both are presents *)
    ignore (step ())
  done
```

## Interface with js_of_ocaml

In the state above, the only way to connect a reactive program to js events, is to call the step function 
in the callback. For example, the following program take a `textarea` element and a `int * int` in parameter.

```ocaml
let%sync machine =
  input checked, unchecked, request;
  output reset;
  loop begin
    trap t begin (
        await checked;
        await request;
        atom (print_endline !!request);
        exit t;
      ) || loop (present unchecked (exit t); pause)
    end;
    emit reset () ; pause
  end

```
Then I must write the following boilerplate code 

```ocaml 
let set_checked, set_unchecked, set_request, get_reset, react =
  machine ((), (), "", ())
in
checkbox_accept##.onclick := handler (fun ev ->
  if Js.to_bool checkbox_accept##.checked then
    set_checked ()
  else
    set_unchecked ();
  ignore @@ react (); Js._true);

request_button##.onclick := handler (fun ev ->
  set_request (Js.to_string @@ text_content##.value);
  ignore @@ react (); Js._true);

);
```

The first statement is an obligation since it initialize the reactive program. However, in the second statement I always says the same thing : set the new signal value and call the step function. This part can be easily generated. That's why we propose the following syntax to bind to js events 

...
