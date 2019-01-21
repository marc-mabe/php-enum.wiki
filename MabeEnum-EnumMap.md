MabeEnum\EnumMap
===============

A map of enumerators (EnumMap&lt;T&gt;) and mixed values.




* Class name: EnumMap
* Namespace: MabeEnum
* This class implements: ArrayAccess, Countable, SeekableIterator




Properties
----------


### $enumeration

    private string $enumeration

The classname of the enumeration type



* Visibility: **private**


### $map

    private array $map = array()

Internal map of ordinal number and value



* Visibility: **private**


### $ordinals

    private array<mixed,integer> $ordinals = array()

List of ordinal numbers



* Visibility: **private**


### $pos

    private integer $pos

Current iterator position



* Visibility: **private**


Methods
-------


### __construct

    mixed MabeEnum\EnumMap::__construct(string $enumeration)

Constructor



* Visibility: **public**


#### Arguments
* $enumeration **string** - &lt;p&gt;The classname of the enumeration type&lt;/p&gt;



### getEnumeration

    string MabeEnum\EnumMap::getEnumeration()

Get the classname of the enumeration



* Visibility: **public**




### getKeys

    array<mixed,\MabeEnum\Enum> MabeEnum\EnumMap::getKeys()

Get a list of map keys



* Visibility: **public**




### getValues

    array<mixed,mixed> MabeEnum\EnumMap::getValues()

Get a list of map values



* Visibility: **public**




### search

    \MabeEnum\Enum|null MabeEnum\EnumMap::search(null|boolean|integer|float|string|array $value, boolean $strict)

Search for the given value



* Visibility: **public**


#### Arguments
* $value **null|boolean|integer|float|string|array**
* $strict **boolean** - &lt;p&gt;Use strict type comparison&lt;/p&gt;



### contains

    boolean MabeEnum\EnumMap::contains(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator)

Test if the given enumerator exists



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**



### offsetExists

    boolean MabeEnum\EnumMap::offsetExists(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator)

Test if the given enumerator key exists and is not NULL



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**



### offsetGet

    mixed MabeEnum\EnumMap::offsetGet(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator)

Get mapped data for the given enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**



### offsetSet

    void MabeEnum\EnumMap::offsetSet(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator, mixed $value)

Attach a new enumerator or overwrite an existing one



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**
* $value **mixed**



### offsetUnset

    void MabeEnum\EnumMap::offsetUnset(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator)

Detach an existing enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**



### seek

    mixed MabeEnum\EnumMap::seek(integer $pos)

Seeks to the given iterator position.



* Visibility: **public**


#### Arguments
* $pos **integer**



### current

    mixed MabeEnum\EnumMap::current()

Get the current value



* Visibility: **public**




### key

    \MabeEnum\Enum|null MabeEnum\EnumMap::key()

Get the current key



* Visibility: **public**




### rewind

    void MabeEnum\EnumMap::rewind()

Reset the iterator position to zero.



* Visibility: **public**




### next

    void MabeEnum\EnumMap::next()

Increment the iterator position by one.



* Visibility: **public**




### valid

    boolean MabeEnum\EnumMap::valid()

Test if the iterator is in a valid state



* Visibility: **public**




### count

    integer MabeEnum\EnumMap::count()

Count the number of elements



* Visibility: **public**



