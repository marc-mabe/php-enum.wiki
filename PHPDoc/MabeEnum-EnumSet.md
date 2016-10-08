MabeEnum\EnumSet
===============

EnumSet implementation in base of an integer bit set




* Class name: EnumSet
* Namespace: MabeEnum
* This class implements: Iterator, Countable




Properties
----------


### $enumeration

    private string $enumeration

The classname of the Enumeration



* Visibility: **private**


### $bitset

    private string $bitset

BitSet of all attached enumerations in little endian



* Visibility: **private**


### $ordinal

    private integer $ordinal

Ordinal number of current iterator position



* Visibility: **private**


### $ordinalMax

    private integer $ordinalMax

Highest possible ordinal number



* Visibility: **private**


Methods
-------


### __construct

    mixed MabeEnum\EnumSet::__construct(string $enumeration)

Constructor



* Visibility: **public**


#### Arguments
* $enumeration **string** - &lt;p&gt;The classname of the enumeration&lt;/p&gt;



### getEnumClass

    string MabeEnum\EnumSet::getEnumClass()

Get the classname of enumeration this set is for



* Visibility: **public**




### getEnumeration

    string MabeEnum\EnumSet::getEnumeration()

Get the classname of the enumeration



* Visibility: **public**




### attach

    void MabeEnum\EnumSet::attach(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Attach a new enumerator or overwrite an existing one



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### detach

    void MabeEnum\EnumSet::detach(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Detach the given enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### contains

    boolean MabeEnum\EnumSet::contains(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Test if the given enumerator was attached



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### current

    \MabeEnum\Enum|null MabeEnum\EnumSet::current()

Get the current enumerator



* Visibility: **public**




### key

    integer MabeEnum\EnumSet::key()

Get the ordinal number of the current iterator position



* Visibility: **public**




### next

    void MabeEnum\EnumSet::next()

Go to the next valid iterator position.

If no valid iterator position is found the iterator position will be the last possible + 1.

* Visibility: **public**




### rewind

    void MabeEnum\EnumSet::rewind()

Go to the first valid iterator position.

If no valid iterator position in found the iterator position will be 0.

* Visibility: **public**




### valid

    boolean MabeEnum\EnumSet::valid()

Test if the iterator in a valid state



* Visibility: **public**




### count

    integer MabeEnum\EnumSet::count()

Count the number of elements



* Visibility: **public**




### isEqual

    boolean MabeEnum\EnumSet::isEqual(\MabeEnum\EnumSet $other)

Check if this EnumSet is the same as other



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet.md)**



### isSubset

    boolean MabeEnum\EnumSet::isSubset(\MabeEnum\EnumSet $other)

Check if this EnumSet is a subset of other



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet.md)**



### isSuperset

    boolean MabeEnum\EnumSet::isSuperset(\MabeEnum\EnumSet $other)

Check if this EnumSet is a superset of other



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet.md)**



### union

    \MabeEnum\EnumSet MabeEnum\EnumSet::union(\MabeEnum\EnumSet $other)

Produce a new set with enumerators from both this and other (this | other)



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet.md)** - &lt;p&gt;Other EnumSet(s) of the same enumeration to produce the union&lt;/p&gt;



### intersect

    \MabeEnum\EnumSet MabeEnum\EnumSet::intersect(\MabeEnum\EnumSet $other)

Produce a new set with enumerators common to both this and other (this & other)



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet.md)** - &lt;p&gt;Other EnumSet(s) of the same enumeration to produce the union&lt;/p&gt;



### diff

    \MabeEnum\EnumSet MabeEnum\EnumSet::diff(\MabeEnum\EnumSet $other)

Produce a new set with enumerators in this but not in other (this - other)



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet.md)** - &lt;p&gt;Other EnumSet(s) of the same enumeration to produce the union&lt;/p&gt;



### symDiff

    \MabeEnum\EnumSet MabeEnum\EnumSet::symDiff(\MabeEnum\EnumSet $other)

Produce a new set with enumerators in either this and other but not in both (this ^ (other | other))



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet.md)** - &lt;p&gt;Other EnumSet(s) of the same enumeration to produce the union&lt;/p&gt;



### getOrdinals

    array<mixed,integer> MabeEnum\EnumSet::getOrdinals()

Get ordinal numbers of the defined enumerators as array



* Visibility: **public**




### getValues

    array<mixed,null>|array<mixed,boolean>|array<mixed,integer>|array<mixed,float>|array<mixed,string> MabeEnum\EnumSet::getValues()

Get values of the defined enumerators as array



* Visibility: **public**




### getNames

    array<mixed,string> MabeEnum\EnumSet::getNames()

Get names of the defined enumerators as array



* Visibility: **public**




### getEnumerators

    array<mixed,\MabeEnum\Enum> MabeEnum\EnumSet::getEnumerators()

Get the defined enumerators as array



* Visibility: **public**




### getBinaryBitsetLe

    string MabeEnum\EnumSet::getBinaryBitsetLe()

Get binary bitset in little-endian order



* Visibility: **public**




### setBinaryBitsetLe

    void MabeEnum\EnumSet::setBinaryBitsetLe(string $bitset)

Set binary bitset in little-endian order

NOTE: It resets the current position of the iterator

* Visibility: **public**


#### Arguments
* $bitset **string**



### getBinaryBitsetBe

    string MabeEnum\EnumSet::getBinaryBitsetBe()

Get binary bitset in big-endian order



* Visibility: **public**




### setBinaryBitsetBe

    void MabeEnum\EnumSet::setBinaryBitsetBe(string $bitset)

Set binary bitset in big-endian order

NOTE: It resets the current position of the iterator

* Visibility: **public**


#### Arguments
* $bitset **string**



### getBitset

    string MabeEnum\EnumSet::getBitset()

Get the binary bitset



* Visibility: **public**




### setBitset

    void MabeEnum\EnumSet::setBitset(string $bitset)

Set the bitset.

NOTE: It resets the current position of the iterator

* Visibility: **public**


#### Arguments
* $bitset **string** - &lt;p&gt;The binary bitset in big-endian order&lt;/p&gt;



### getBit

    boolean MabeEnum\EnumSet::getBit($ordinal)

Get a bit at the given ordinal number



* Visibility: **private**


#### Arguments
* $ordinal **mixed** - &lt;p&gt;int Ordinal number of bit to get&lt;/p&gt;



### setBit

    void MabeEnum\EnumSet::setBit($ordinal)

Set a bit at the given ordinal number



* Visibility: **private**


#### Arguments
* $ordinal **mixed** - &lt;p&gt;int Ordnal number of bit to set&lt;/p&gt;



### unsetBit

    void MabeEnum\EnumSet::unsetBit($ordinal)

Unset a bit at the given ordinal number



* Visibility: **private**


#### Arguments
* $ordinal **mixed** - &lt;p&gt;int Ordinal number of bit to unset&lt;/p&gt;


