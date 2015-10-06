This page explain what coding style and standards we expect from developer. We aim to make the code readable and simple to follow, thus we expect developer to follow those simple formatting principles. The page covers various formatting topics and gives examples where needed.

### Indentation

Use an indent of 4 spaces and no tab characters. Make sure your editor is configured accordingly to prevent insertion of new tabs. Avoid indenting the main script level.

    <?php

    $a = 1;
    if ($a == 1) {
        do_something();
    }

### Line endings

Use standard Unix text format. Lines must end only with a linefeed (LF). Avoid trailing whitespaces.

### Wrapping lines

When wrapping a line, indent the follow-on line by 8 spaces rather than 4. For example:

    if (a_long_condition() &&
            a_nother_long_condition()) {
        do_something();
    }

Using eight spaces makes it easier to spot the difference between wrapped lines and indented blocks.

### Control statements

Use inner brackets to improve logical grouping. Indent with 4 spaces.

    if ($x == $y) {
        $a = $b;
    } else if ($x == $z) {
        $a = $c;
    } else {
        $a = $d;
    }

    foreach ($array as $key => $value) {
        do_something($value);
    }

### Functions

Function names are preceded by the tagsets file name in which they are found, followed by two underscores. Function names are all lowercase, underscores are allowed.

    experimentmail__send_reminder($param1, $param2) {
        // Function body code.
        ...
    }

* There a number of existing function names that do not comply with this style, they will be changed over time.
* Exempted are functions in external code libraries that were included in ORSEE as is (in `tagsets/class.*`).

New functions that fit functionally into existing tagsets should be located there. Functions of a complete new feature/module can go into a new tagset.

### Other notes

Changes to the database structure are to be avoided, existing tables should be used wherever possible. Features that require changes to the database structure (other than bugfixes) will only be included in major new releases.

Any new feature/functionality needs to be able to switched on/off such that ORSEE default behavior can be achieved.

No parameters of features are to be hard-coded, they should go into `config/system.php` so they can be changed in the online configuration.

New features should not interfere with existing features.

### Useful links
* [How to configure vim to stop using tabs](http://stackoverflow.com/questions/234564/tab-key-4-spaces-and-auto-indent-after-curly-braces-in-vim)