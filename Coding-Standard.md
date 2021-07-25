Coding Standards: (PHP)


**Naming Conventions #**
Functions name:
Functions name starts with the word “function”. For example:

Function Name_of_function(){
// Code;
}



**Class Name:**
Class names are declared with the keyword “class”. Example:
class class_name(){
 //Code;

}

=================================================== 

**Opening and Closing PHP Tags #**
When embedding multi-line PHP snippets within an HTML block, the PHP open and close tags must be on a line by themselves.
Correct (Multiline):


function foo() {
    ?>
    <div>
        <?php
        echo bar(
            $baz,
            $bat
        );
        ?>
    </div>
    <?php
}

**Correct (Single Line):**
	<input name="<?php echo esc_attr( $name ); ?>" />

**Incorrect:**
	if ( $a === $b ) { ?>
<some html>
<?php }
===================================================

**Brace Style #**
Braces shall be used for all blocks in the style shown here:

if ( condition ) {
    action1();
    action2();
} elseif ( condition2 && condition3 ) {
    action3();
    action4();
} else {
    defaultaction();
}

If you have a really long block, consider whether it can be broken into two or more shorter blocks, functions, or methods, to reduce complexity, improve ease of testing, and increase readability.

Braces should always be used, even when they are not required:
if ( condition ) {
    action0();
}
 
if ( condition ) {
    action1();
} elseif ( condition2 ) {
    action2a();
    action2b();
}
 
foreach ( $items as $item ) {
    process_item( $item );
}
===================================================

**Indentation #**
Your indentation should always reflect logical structure. Use real tabs and not spaces, as this allows the most flexibility across clients.
Exception: if you have a block of code that would be more readable if things are aligned, use spaces:

[tab]$foo   = 'somevalue';
[tab]$foo2  = 'somevalue2';
[tab]$foo34 = 'somevalue3';
[tab]$foo5  = 'somevalue4';
===================================================

**Single and Double Quotes #**
Use single and double quotes when appropriate. If you’re not evaluating anything in the string, use single quotes. You should almost never have to escape quotes in a string, because you can just alternate your quoting style, like so:

echo '<a href="/static/link" title="Yeah yeah!">Link name</a>';
echo "<a href='$link' title='$linktitle'>$linkname</a>";
===================================================



**Database Connection # **

<?php

$servername = "localhost";
$dBUsername = "root";
$dBPassword = "";
$dBName = "";

$conn = mysqli_connect($servername, $dBUsername, $dBPassword, $dBName);

if (!$conn) {
	die("Connection failed: ".mysqli_connect_error());
}


