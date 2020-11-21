
# toutes les commandes suivantes commence par ansible

## base

### voir la version d'ansible
`ansible --version`

_cela affichera ansible 1.9.3 par exemple_

## hosts

### voir tous les hosts
`ansible --list-hosts all`
ou 
`ansible --list-hosts "*"`

### voir un group 
`ansible --list-hosts server`

_cela affichera tous les hosts sous [server]_

### voir un host
`ansible --list-hosts db01`

_cela affichera db01_
 
### avec un regex
`ansible --list-hosts db*`

_cela affichera db01 db2 etc...._

### cumul de host
`ansible --list-hosts database:server`

_cela affichera les hosts du group [database] et du group [server]_

### avec un index
`ansible --list-hosts database[0]`

_cela affichera le premier element du group [database]_

### avec une negation
`ansible --list-hosts \!database`

_cela affichera tous les hosts sauf sauf ceux du group [database]_





