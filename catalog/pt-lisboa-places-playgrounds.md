---
id: pt-lisboa-places-playgrounds
repo: spikinglabs/pt-lisboa-places-playgrounds
domain: places
---
**Decision it helps with:** where to take children to play near where you are in Lisbon.

Public playgrounds inside the municipality of Lisbon, from
[OpenStreetMap](https://www.openstreetmap.org/) (`leisure=playground`, without playgrounds
mapped as private). Every record has a position (`lat`, `lon`) and `source_ref`, the map
object as `type/id`: `https://www.openstreetmap.org/<source_ref>` opens it. About four in ten
playgrounds have no name in OpenStreetMap; operator, street and wheelchair access are filled
only where someone mapped them, so an empty field means "not mapped", not "no".

Credit: © OpenStreetMap contributors. This dataset is offered under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
