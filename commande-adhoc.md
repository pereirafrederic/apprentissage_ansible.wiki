# adhoc

## base

`ansible -m {{nom du module}} -a {{arguments}} {{hosts visés}} `

_-m {{nom du module}} pour dire qu'on utilise le module {{nom du module}} _
_-a {{arguments}} permet de passer des arguments
_{{hosts visés}} host ciblé par la commande_



## module

### command
`ansible -m command -a "hostname" all `

module: command
argument : 'hostname pour retourner le hostname


_cela donne un retour du type_
`TODO rajouter le retour`

**si aucun module est spécifié, c'est le module command qui est utilise**

### ping 
`ansible -m ping all`

_cela donne un retour du type_
`TODO rajouter le retour`



# reponse

_rc pour return code_

## success

cela affiche 
`| success | rc=0`


## failed

`| failed| rc=1`

