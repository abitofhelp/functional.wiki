The short answer is my desire for SPARK formal verification and maximum portability.  Using tagged types could draw in complications like:

* Dynamic dispatch vs Static Dispatch: The former is harder to prove. 
* Class-wide types and access-to-tagged patterns are restricted in SPARK. 
* Simple discriminated records have uncomplicated proof semantics.

I am not a SPARK expert, but after investigating my options, I selected discriminating records.

Additional considerations (some donated by Claude Code):

* Option, Result, and Either are algebraic data types (sum types), not object-oriented hierarchies. Using tagged types suggests extensibility and may lead to development using reference semantics and access types, which is not appropriate here.
* Option and Result should be values, not instances of objects.
* No runtime overhead since discriminated records have zero hidden overhead using static dispatching, where tagged types carry a hidden tag for dynamic dispatching.

Finally, dot notation…  Tagged types enable dot notation.  However, you can access the discriminant directly, and with ‘use’ or ‘renaming’, the prefix notation isn’t overwhelming.

if Optional_Number.Has_Value then
     Put_Line (Optional_Number.Value'Image);
end if;


use My_Option;
  if Is_Some (X) and then Value (X) > 0 then ...

### TRADE-OFFS
I asked Claude Code for a summary, and the following table shows a consise comparison:
The dot-notation convenience doesn't outweigh the SPARK compatibility, value semantics, and conceptual correctness of discriminated records for sum types.

  | Concern        | Tagged Types     | Discriminated Records |
  |----------------|------------------|-----------------------|
  | SPARK          | Limited support  | Full support          |
  | Semantics      | Object/reference | Value/algebraic       |
  | Extensibility  | Open (unwanted)  | Closed (correct)      |
  | Overhead       | Tag field        | None                  |
  | Categorization | Complex          | Pure/Preelaborate OK  |
  | Syntax         | Dot notation     | Prefix or use clause  |
