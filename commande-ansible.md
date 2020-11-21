
# toutes les commandes suivantes commence par ansible

## voir tous les hosts
`ansible --list-hosts all`
ou 
`ansible --list-hosts "*"`

## voir un group 
`ansible --list-hosts server`
_cela affichera tous les hosts sous [server]_

## voir un host
`ansible --list-hosts db01`
_cela affichera db01_
 
## avec un regex
`ansible --list-hosts db*`
_cela affichera db01 db2 etc...._
