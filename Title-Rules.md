KATE NEEDS TO UPDATE

Rules for title parser:

If “by” (case insensitive) found, truncate title
If “.” within what’s left, truncate at first “.”
if “or” or “a novel”, strip “:”, “;”, “,” from end of string,
  truncate before string
truncate at ;
review any strings still > 40 char


if 0 honorific:
  right truncate

if 1 honorific and 1 period:
  skip

if 1 honorific and more than one period:
  truncate

if 1+ honorific and 1+ period:
  don't truncate

if # honorific < # periods:
  truncate, assuming last period isn't an honorific.