MabeEnum\Enum
===============

Class to implement enumerations for PHP 5 (without SplEnum)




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

    private array $constants = array()

An array of available constants by class



* Visibility: **private**
* This property is **static**.


### $instances

    private array $instances = array()

Already instantiated enumerators



* Visibility: **private**
* This property is **static**.


Methods
-------


### __construct

    mixed MabeEnum\Enum::__construct(null|boolean|integer|float|string $value, integer|null $ordinal)

Constructor



* Visibility: **private**


#### Arguments
* $value **null|boolean|integer|float|string** - &lt;p&gt;The value of the enumerator&lt;/p&gt;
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

    null|boolean|integer|float|string MabeEnum\Enum::getValue()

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

    boolean MabeEnum\Enum::is(mixed $enumerator)

Compare this enumerator against another and check if it's the same.



* Visibility: **public**


#### Arguments
* $enumerator **mixed**



### get

    static MabeEnum\Enum::get(static|null|boolean|integer|float|string $value)

Get an enumerator instance of the given value or instance



* Visibility: **public**
* This method is **static**.


#### Arguments
* $value **static|null|boolean|integer|float|string**



### byValue

    static MabeEnum\Enum::byValue(mixed $value)

Get an enumerator instance by the given value



* Visibility: **public**
* This method is **static**.


#### Arguments
* $value **mixed**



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
* $ordinal **integer** - &lt;p&gt;The ordinal number or the enumerator&lt;/p&gt;



### getByName

    static MabeEnum\Enum::getByName(string $name)

Get an enumerator instance by the given name



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string** - &lt;p&gt;The name of the enumerator&lt;/p&gt;



### getByOrdinal

    static MabeEnum\Enum::getByOrdinal(integer $ordinal)

Get an enumeration instance by the given ordinal number



* Visibility: **public**
* This method is **static**.


#### Arguments
* $ordinal **integer** - &lt;p&gt;The ordinal number or the enumerator&lt;/p&gt;



### clear

    void MabeEnum\Enum::clear()

Clear all instantiated enumerators of the called class

NOTE: This can break singleton behavior ... use it with caution!

* Visibility: **public**
* This method is **static**.




### getEnumerators

    array<mixed,static> MabeEnum\Enum::getEnumerators()

Get a list of enumerator instances ordered by ordinal number



* Visibility: **public**
* This method is **static**.




### getValues

    array<mixed,mixed> MabeEnum\Enum::getValues()

Get a list of enumerator values ordered by ordinal number



* Visibility: **public**
* This method is **static**.




### getNames

    array<mixed,string> MabeEnum\Enum::getNames()

Get a list of enumerator names ordered by ordinal number



* Visibility: **public**
* This method is **static**.




### getOrdinals

    mixed MabeEnum\Enum::getOrdinals()





* Visibility: **public**
* This method is **static**.




### getConstants

    array MabeEnum\Enum::getConstants()

Get all available constants of the called class



* Visibility: **public**
* This method is **static**.




### has

    boolean MabeEnum\Enum::has(static|null|boolean|integer|float|string $value)

Is the given enumerator part of this enumeration



* Visibility: **public**
* This method is **static**.


#### Arguments
* $value **static|null|boolean|integer|float|string**



### detectConstants

    array MabeEnum\Enum::detectConstants(string $class)

Detect all available constants by the given class



* Visibility: **private**
* This method is **static**.


#### Arguments
* $class **string**



### __callStatic

    static MabeEnum\Enum::__callStatic(string $method, array $args)

Get an enumerator instance by the given name.

This will be called automatically on calling a method
with the same name of a defined enumerator.

* Visibility: **public**
* This method is **static**.


#### Arguments
* $method **string** - &lt;p&gt;The name of the enumeraotr (called as method)&lt;/p&gt;
* $args **array** - &lt;p&gt;There should be no arguments&lt;/p&gt;


