MabeEnum\EnumMap
===============

A map of enumerators (EnumMap&lt;T&gt;) and mixed values.




* Class name: EnumMap
* Namespace: MabeEnum
* This class implements: ArrayAccess, Countable, Iterator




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




### attach

    void MabeEnum\EnumMap::attach(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator, mixed $data)

Attach a new enumerator or overwrite an existing one



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string**
* $data **mixed**



### contains

    boolean MabeEnum\EnumMap::contains(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Test if the given enumerator exists



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string**



### detach

    void MabeEnum\EnumMap::detach(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Detach an enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string**



### offsetExists

    boolean MabeEnum\EnumMap::offsetExists(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Test if the given enumerator exists



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string**



### offsetGet

    mixed MabeEnum\EnumMap::offsetGet(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Get mapped data for the given enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string**



### offsetSet

    void MabeEnum\EnumMap::offsetSet(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator, mixed $data)

Attach a new enumerator or overwrite an existing one



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string**
* $data **mixed**



### offsetUnset

    void MabeEnum\EnumMap::offsetUnset(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Detach an existing enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string**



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



