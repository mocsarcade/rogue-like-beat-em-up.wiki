# Styleguide #

#### Indentation ####

All code should be indented 4 spaces. No tabs!

#### Line Length ####

Each line of code should be shorter than 80 characters.

#### Curly Braces ####

Use egyptian brackets.

    // good
    function example() {
    
    // bad
    function example()
    {

#### Semicolons ####

Don't end your code with semicolons.

#### Quotes ####

Use double quotes instead of single quotes.

#### Whitespace ####

Put space around your code.

    // good
    array = [1, 2, 3, 4, 5]
    equation = 1 + 2 + 3 + 4 + 5
    subroutine = function() { ... }
    
    // bad
    array=[1,2,3,4,5]
    equation=1+2+3+4+5
    subroutine=function(){...}

#### Naming ####

Most variable name should be camel-cased.

    // good
    var someThing = new Thing()
    var anotherThing = new Thing()
    
    // bad
    var some_thing = new thing()
    var another_thing = new thing()


Most constant names should be all uppercase.

    var WIDTH = 256
    var HEIGHT = 144

Most file names should match the name of what is being exported.

    // good
    var Octopus = require("./Octopus.js")
    
    // bad
    var Squid = require("./Octopus.js")

#### File Structure ####