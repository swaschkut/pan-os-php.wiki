you like to move Address objects into the Panorama DeviceGroup where it is used?

1. address-group objects:

`pan-os-php type=address in=api://PANORAMA-MGMT-IP actions=move:CHILD-DG location=shared 'filter=(reflocation is.only CHILDDG) and (object is.group)'`

2. address objects:

`pan-os-php type=address in=api://PANORAMA-MGMT-IP actions=move:CHILD-DG location=shared 'filter=(reflocation is.only CHILDDG) and !(object is.group)'`

