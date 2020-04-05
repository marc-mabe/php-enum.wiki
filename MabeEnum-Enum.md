MabeEnum\Enum
===============

Abstract base enumeration class.




* Class name: Enum
* Namespace: MabeEnum
* This is an **abstract** class





Properties
----------


### $value

    private null $value

The selected enumerator value



* Visibility: **private**


### $ordinal

    private null $ordinal

The ordinal number of the enumerator



* Visibility: **private**


### $constants

    private \MabeEnum\array<class-string<Enum>, $constants = array()

A map of enumerator names and values by enumeration class



* Visibility: **private**
* This property is **static**.


### $names

    private \MabeEnum\array<class-string<Enum>, $names = array()

A List of available enumerator names by enumeration class



* Visibility: **private**
* This property is **static**.


### $instances

    private \MabeEnum\array<class-string<Enum>, $instances = array()

A map of enumerator names and instances by enumeration class



* Visibility: **private**
* This property is **static**.


Methods
-------


### __construct

    mixed MabeEnum\Enum::__construct(null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, $value, integer|null $ordinal)

Constructor



* Visibility: **private**


#### Arguments
* $value **null|boolean|integer|float|string|MabeEnum\array&lt;int|MabeEnum\string,** - &lt;p&gt;mixed&gt; $value   The value of the enumerator&lt;/p&gt;
* $ordinal **integer|null** - &lt;p&gt;The ordinal number of the enumerator&lt;/p&gt;



### __toString

    string MabeEnum\Enum::__toString()

Get the name of the enumerator



* Visibility: **public**




### __clone

    mixed MabeEnum\Enum::__clone()





* Visibility: **private**




### __sleep

    mixed MabeEnum\Enum::__sleep()





* Visibility: **public**




### __wakeup

    mixed MabeEnum\Enum::__wakeup()





* Visibility: **public**




### getValue

    null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, MabeEnum\Enum::getValue()

Get the value of the enumerator



* Visibility: **public**




### getName

    string MabeEnum\Enum::getName()

Get the name of the enumerator



* Visibility: **public**




### getOrdinal

    integer MabeEnum\Enum::getOrdinal()

Get the ordinal number of the enumerator



* Visibility: **public**




### is

    boolean MabeEnum\Enum::is(static|null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, $enumerator)

Compare this enumerator against another and check if it's the same.



* Visibility: **public**


#### Arguments
* $enumerator **static|null|boolean|integer|float|string|MabeEnum\array&lt;int|MabeEnum\string,** - &lt;p&gt;mixed&gt; $enumerator An enumerator object or value&lt;/p&gt;



### get

    static MabeEnum\Enum::get(static|null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, $enumerator)

Get an enumerator instance of the given enumerator value or instance



* Visibility: **public**
* This method is **static**.


#### Arguments
* $enumerator **static|null|boolean|integer|float|string|MabeEnum\array&lt;int|MabeEnum\string,** - &lt;p&gt;mixed&gt; $enumerator An enumerator object or value&lt;/p&gt;



### byValue

    static MabeEnum\Enum::byValue(null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, $value)

Get an enumerator instance by the given value



* Visibility: **public**
* This method is **static**.


#### Arguments
* $value **null|boolean|integer|float|string|MabeEnum\array&lt;int|MabeEnum\string,** - &lt;p&gt;mixed&gt; $value Enumerator value&lt;/p&gt;



### byName

    static MabeEnum\Enum::byName(string $name)

Get an enumerator instance by the given name



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string** - &lt;p&gt;The name of the enumerator&lt;/p&gt;



### byOrdinal

    static MabeEnum\Enum::byOrdinal(integer $ordinal)

Get an enumeration instance by the given ordinal number



* Visibility: **public**
* This method is **static**.


#### Arguments
* $ordinal **integer** - &lt;p&gt;The ordinal number of the enumerator&lt;/p&gt;



### getEnumerators

    array<mixed,static> MabeEnum\Enum::getEnumerators()

Get a list of enumerator instances ordered by ordinal number



* Visibility: **public**
* This method is **static**.




### getValues

    \MabeEnum\(null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, MabeEnum\Enum::getValues()

Get a list of enumerator values ordered by ordinal number



* Visibility: **public**
* This method is **static**.




### getNames

    \MabeEnum\array<int, MabeEnum\Enum::getNames()

Get a list of enumerator names ordered by ordinal number



* Visibility: **public**
* This method is **static**.




### getOrdinals

    array<mixed,integer> MabeEnum\Enum::getOrdinals()

Get a list of enumerator ordinal numbers



* Visibility: **public**
* This method is **static**.




### getConstants

    \MabeEnum\array<string, MabeEnum\Enum::getConstants()

Get all available constants of the called class



* Visibility: **public**
* This method is **static**.




### noAmbiguousValues

    boolean MabeEnum\Enum::noAmbiguousValues(\MabeEnum\array<string, $constants)

Test that the given constants does not contain ambiguous values



* Visibility: **private**
* This method is **static**.


#### Arguments
* $constants **MabeEnum\array&lt;string,** - &lt;p&gt;null|bool|int|float|string|array&lt;int|string, mixed&gt;&gt; $constants&lt;/p&gt;



### has

    boolean MabeEnum\Enum::has(static|null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, $enumerator)

Test if the given enumerator is part of this enumeration



* Visibility: **public**
* This method is **static**.


#### Arguments
* $enumerator **static|null|boolean|integer|float|string|MabeEnum\array&lt;int|MabeEnum\string,** - &lt;p&gt;mixed&gt; $enumerator&lt;/p&gt;



### hasValue

    boolean MabeEnum\Enum::hasValue(null|boolean|integer|float|string|\MabeEnum\array<int|\MabeEnum\string, $value)

Test if the given enumerator value is part of this enumeration



* Visibility: **public**
* This method is **static**.


#### Arguments
* $value **null|boolean|integer|float|string|MabeEnum\array&lt;int|MabeEnum\string,** - &lt;p&gt;mixed&gt; $value&lt;/p&gt;



### hasName

    boolean MabeEnum\Enum::hasName(string $name)

Test if the given enumerator name is part of this enumeration



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string**



### __callStatic

    static MabeEnum\Enum::__callStatic(string $method, \MabeEnum\array<mixed> $args)

Get an enumerator instance by the given name.

This will be called automatically on calling a method
with the same name of a defined enumerator.

* Visibility: **public**
* This method is **static**.


#### Arguments
* $method **string** - &lt;p&gt;The name of the enumerator (called as method)&lt;/p&gt;
* $args **MabeEnum\array&lt;mixed&gt;** - &lt;p&gt;There should be no arguments&lt;/p&gt;


