There are various types of paralles as outlined here:
https://suttacentral.net/zz4/zz/test

The raw data is here:
https://github.com/suttacentral/sc-data/blob/master/relationship/parallels.json

## Explanation on json notation

Because of the complexity of the possible relationships, some explanation of the code is needed.

### Full parallels

Full parallels are for instance:

`"parallels": ["dn1","da21","sht-sutta16","t21","up3.050"]`

This means that all 5 items mentioned in the list are full parallels of each other and this is reversable. If A is a full parallel to B, this is also the other way around. In the list for DN1 you will then find:

<table>
<tbody>
  <tr>
    <td rowspan=4>dn1</td>
    <td>⮀</td>
    <td>da21</td>
  </tr>
  <tr>
    <td>⮀</td>
    <td>sht-sutta16</td>
  </tr>
  <tr>
    <td>⮀</td>
    <td>t21</td>
  </tr>
  <tr>
    <td>⮀</td>
    <td>up3.050</td>
  </tr>
</tbody>
</table>

And in the list for da21 you see exactly the same:
<table>
<tbody>
  <tr>
    <td rowspan=4>da211</td>
    <td>⮀</td>
    <td>dn1</td>
  </tr>
  <tr>
    <td>⮀</td>
    <td>sht-sutta16</td>
  </tr>
  <tr>
    <td>⮀</td>
    <td>t21</td>
  </tr>
  <tr>
    <td>⮀</td>
    <td>up3.050</td>
  </tr>
</tbody>
</table>

And the same is true for the other items in the list.

### Resembling parallels

Resembling parallels are a bit more complicated. The relationship is not reversed. In most cases it can be implied that if A is a resembling parallels of B, B is also a resembling parallel of A, but not all. Therefore we have to have a different notation. So to add resembling parallels to our list we add a `~` in front.

`"parallels": ["dn1","da21","sht-sutta16","t21","up3.050","~sf41","~sf48","~t1548.126","~mn36"]`

This shows for each of the first 5 items in the list as:



This means that `sf41` will show up in the lists of the first 5 items as a resembling parallel, but not in the lists of the other items indicated with a `~`. Also, unless we specifically specify this, nothing will show up in the list for sf41 either. So therefore you add the following entry:

`"parallels": ["dn1","da21","sht-sutta16","t21","~up3.050","sf41"]`

