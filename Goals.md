## Goals ##
* [ ] New syntax (SDLang) while providing backward compatibility for typical
      Makefiles
* [ ] Machine-parseable versions of commands
* [ ] Functions as a library (so that other programs can wrap core
      functionality without having to call the application as a program)
* [ ] Ability to ignore errors that occur in a rule, which then recalculates
      which rules can still be run and runs them
* [ ] Rule visibility (public, with descriptions, and private, without);
      Private rules can only be executed w/ a special option

## Nongoals ##

* A GUI. This application is meant to be user-friendly from the console, and as
  such building up a full graphical user interface provides no advantage.