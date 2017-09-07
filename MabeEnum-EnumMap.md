MabeEnum\EnumMap
===============

A map of enumerator keys of the given enumeration (EnumMap&lt;T&gt;)
based on SplObjectStorage




* Class name: EnumMap
* Namespace: MabeEnum
* Parent class: SplObjectStorage





Properties
----------


### $enumeration

    private string $enumeration

The classname of the enumeration type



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



### getHash

    string MabeEnum\EnumMap::getHash(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Get a unique identifier for the given enumerator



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



