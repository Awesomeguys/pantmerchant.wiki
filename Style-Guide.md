For this project, we will be using a _modified_ version of the [Mono Coding Guidelines](http://www.mono-project.com/community/contributing/coding-guidelines/#style-guidelines). Mono is great, but they do a few things I disagree with. Except where _directly specified_ all code formatting will use the Mono Guidelines. Anyone who disagrees can fight me.

Exceptions:

### To Use Braces or Not to Use Braces

Mono:
> Avoid using unnecessary open/close braces, vertical space is usually limited:

> good:

>     if (a)
>         code ();

> bad:

>     if (a) {  
>         code ();  
>     }

For this project, we _will_ use unnecessary open/close braces. One line if statements are quicker to write, but much less common. This makes it less likely that people are used to reading them, and will be less easy to understand as a result. They are also traps. 

    if (a)
        code ();

and

    if (a);
        code ();

Are virtually indistinguishable. The second block will always execute the `code ();` statement as the `if (a);` statement is terminated immediately. This is annoying to debug, and is easily avoided with brackets.

### This

Mono:

> The use of “this.” as a prefix in code is discouraged, it is mostly redundant. In general, since internal variables are lowercase and anything that becomes public starts with an uppercase letter, there is no ambiguity between what the “Foo” and “foo” are. The first is a public property or field, the second is internal property or field.

> Good:

>     class Foo {
>         int bar;
>  
>         void Update (int newValue)
>         {
>             bar = newValue;
>         }
>  
>         void Clear ()
>         {
>             Update ();
>         }
>     }

> Bad:

>     class Foo {
>         int bar;
>  
>         void Update (int newValue)
>         {
>             this.bar = newValue;
>         }
>  
>         void Clear ()
>         {
>             this.Update ();
>         }
>     }

The use of this as a prefix makes code no harder to read, but makes it _immediately_ obvious that you are modifying a member of the current class _without_ having to remember the naming convention used or worry about whether someone has used the wrong case. _Always_ use the `this.` prefix for class members.

### Other than that, Mono is fantastic. Go nuts.