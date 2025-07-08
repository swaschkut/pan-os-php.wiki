pan-os-php can rename address object and pick the recursive DNS name for an ip-address value.
Therefor the pan-os-php container must be extended to use your company DNS Server


docker pull swaschkut/pan-os-php:latest_root_user
docker run  --name panosphp --rm -v ${PWD}:/share -it swaschkut/pan-os-php:latest_root_user

apt-get install host

vi /etc/resolve.conf

nameserver a.b.c.d


***


`pan-os-php type=address in=api://PANORAMA-MGMT-IP actions=name-rename:$$resolve-dns$$ location=any`


the following renaming options are available:

pan-os-php type=address help name-rename

***********************************************
*********** pan-os-php.php type=address UTILITY **************

- PAN-OS-PHP version: 2.1.38 [UNIX] [8.4.7]
  *** help for Action name-Rename:stringFormula


Listing arguments:


-- stringFormula :
OPTIONAL
type=string

This string is used to compose a name. You can use the following aliases :
- $$current.name$$ : current name of the object
- $$netmask$$ : netmask
- $$netmask.blank32$$ : netmask or nothing if 32
- $$reverse-dns$$ : value truncated of netmask if any
- $$value$$ : value of the object
- $$value.no-netmask$$ : value truncated of netmask if any
- $$tag$$ : name of first tag object - if no tag attached '' blank


These options can be concatinated to generate a  complete new address object name.