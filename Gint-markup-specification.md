## TLDR

```
[fg.green]hello world[-fg.green]!!!!!!

[~br]

[fg.green]hello world[-]!!!!!!

[~br]

[fg.red,bg:white]hello world[-]!!!!!![-fg.red]

[~br]

[~date:HH:mm tt] hello world!!!!!!

[~br]

[[[~date:HH:mm]]] hello world!!!!!!
```
![Markup tldr](https://github.com/gmich/Gint/blob/features/out-markdown/Content/markup_tldr.png)

## Syntax

### Enclose format tags within square brackets [] aka "scope". 
  End tags should start with a dash symbol "-"

**Example:**

    [tag] Some text [-tag]


### Whitespaces are valid characters within tags

**Example:**

    [this is valid] Some text [-this is valid] 


### Multiple tags should be separated by comma 

**Example:**

    [tag1,tag2] Some text [-tag1,-tag2]


### Start / end tags can be in the same scope

**Example:**
 
    tag1 closes and tag3 starts
    [tag1,tag2] Some [-tag1,tag3] text [-tag2,-tag3]


### Tags that don't require a closing tag should start with the symbol "~"

**Example:**

    [~tag that does not close] some text


### Start tags can have variables. Variables are parsed after a ":" character. Variables in end tags are not allowed.

**Example:**

    [tag:this is a variable] some text [-tag]


### To escape reserved characters, like the character of scope start "[" , insert it twice.

**Example:**

    This [[ escapes the scope start character.
    [tag ]] with escaped tag end character]


### A shortcut for closing the last tag is to use [-]

**Example:**

    [tag] This closes tag [-]


### Any linting / parsing for warnings and errors are added in the diagnostic collection

**Example:**

    [tag] Hello world
    Error: Unterminated tag.

## Markup writer API

        protected abstract bool OnLintingError(DiagnosticCollection diagnostics, string text);
        protected abstract void Bind(MarkupSyntaxToken[] tokens, string text, DiagnosticCollection diagnostics);

        protected abstract void StartOfStream();
        protected abstract void EndOfStream();

        protected abstract void FormatStart(string tag, string variable);
        protected abstract void FormatEnd(string tag, string variable);
        protected abstract void FormatToken(string tag, string variable);

        protected abstract void NewLine();
        protected abstract void PrintWhitespace(string whitespace);
        protected abstract void PrintText(string text);