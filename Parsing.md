## Parsing
Parsing is the act of converting inputted text of some sort (in our case from
a `Makefile`) into some internal representation (the internal `Target` type).
Since `SMake` supports multiple formats (mostly for backward compatibility), a
description of the process is added here. This is for technical purposes only.

Different formats (POSIX, GNU, and `SMake`) each have different file and target
types. All target types implement a special `Target` trait that provides
uniform access to them, and all file types implement a `File` trait for the
same reason.

The parsing process begins by requesting the `File` for a list of mid-parsed
targets. The type of these targets is `TargetMidParse<T>`, where `T` represents
extra data that each target holds that is specific to that format.
`TargetMidParse` holds this data:
* The primary name of the target
* Output file paths (as strings)
* Input file paths and dependency names OR a mixed dependency list
* Additional data specified by the `T` generic parameter.
* `T` must implement the `TargetExt` trait, which requires a few functions
	to be implemented:
	* `has_name(TargetMidParse<T>)`: Checking whether the target has a given
		name. A default implementation is provided, which checks against the
		primary name of the target.
	It also requires that a type may be provided, which specifies the `Format`
	type associated with the target.

`TargetMidParse` offers the `into_target` function, which takes itself by
value, a hash map of parsed targets, and a list of mid-parsed targets. Then,
using information from both lists, it converts itself to a `Target<T>` and
inserts itself in the final hash map. During this, if it has mixed
dependencies, it separates them into lists of input files and dependencies. It
converts input files and output files into paths. The `Target<T>` is fully
parsed. One small bug (of sorts) is that the dependencies are stored as either
a list of names or as a list of target references. But once parsing is done
that dependency list is _guaranteed_ to be a list of references. The
`Target::dependencies` function will return it as such (the dependencies cannot
be accessed directly), and panic if the above assertion is false.

BUG: Targets of different formats cannot currently by used together.

TODO: Add virtual dependency checking

### Parsing Flowchart
* Get file format (extension-based)
* Read file
* Parse file into mid-parse target list
* Create a final hash map of targets (size is the size of the target list)
* For each mid-parse target:
	* Remove it from the list
	* Convert it into a `Target` (given the hash map (mutably) and target list)
	* Store the target in the hash map
	* TODO: Find virtual dependencies here
* For each target in the hash map:
	* For each target dependency (via `into_iter`)
		* Find a corresponding target by reference
		* Convert to that reference
	* Store the results back in the target
* Return target hash map

