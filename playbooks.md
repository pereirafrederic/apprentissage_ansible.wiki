# playbooks

## command in playbook

---
- hosts: all
  tasks:
    - **command**: hostname

![https://github.com/pereirafrederic/apprentissage_ansible/blob/main/demo.PNG](voir image)

est l'équivalent de la commande adhoc

`ansible -m commande -a "hostname all`

## module apt

### exemple loadbalancer
     
---
- hosts: loadbalancer
  tasks: 
    - name: install ngnix
      **apt**: name=ngnix state=present update_cache=yes
      

_{{update_cache}} permet de 


### exemple database mysql

--- 
- hosts: database
  tasks:
    - name: install mysql
      **apt**: name=mysql-server state=present update_cache=yes


## become 

installer par ngnix demande une escalation

---
- hosts: loadbalancer
  **become**: true
  tasks: 
    - name: install ngnix
      apt: name=ngnix state=present update_cache=yes

_ cela fait qu'on execute le playbook en faisant sudo avant_    

## with_items

---
- hosts: webserver
  become: true
  tasks: 
    - name: intall apache2
      apt: name=apache2 state=present update_cache=true

    - name: intall apache3
      apt: name=apache3 state=present update_cache=true


devient en utlisant jinja et with_items

---
- hosts: webserver
  become: true
  tasks: 
    - name: intall all components
      apt: name=**{{item}}** state=present update_cache=true
      **with_items**:
        - apache2
        - apache3

_jina utilise {{}} pour utiliser des variables_


## module service



---
- hosts: loadbalancer
  tasks: 
    - name: install ngnix
      apt: name=ngnix state=present update_cache=yes

    - name: ensure ngnix is started
      **service**: name=ngnix state=started enabled=yes

_service est un module_
_state d'un service (started, stop, restarted)_
_enable TOOD_

parfois le name apt ne correspond pas au name du service (appelé sequel en anglais)
par exemple
* apt = mysql-server  
* service = mysql
  


## apache module

---
- hosts: webserver
  become: true
  tasks:
    - name: install web components
      apt: name={{item}} state=present update_cache=yes
      with_items:
        - apache2
        - libapache2-mod-wsgi
        - python-pip
        - python-virtualenv
 
    - name: ensure apache2 started
      service: name=apache2 state=started enabled=yes

    - name: ensure mod_wsgi enabled
      **apache_module**: state=present name=wsgi

_ là il faudrait refaire un restart de apache2 pour prendre en compte l'action apache_module_
_on utilise alors handlers  et notify_

## handlers -  notify

---
- hosts: webserver
  become: true
  tasks:
    - name: install web components
      apt: name={{item}} state=present update_cache=yes
      with_items:
        - apache2
        - libapache2-mod-wsgi
        - python-pip
        - python-virtualenv
 
    - name: ensure apache2 started
      service: name=apache2 state=started enabled=yes

    - name: ensure mod_wsgi enabled
      apache_module: state=present name=wsgi
      **notify**: restart apache2

  **handlers**:
    - name: restart apache2
      service: name=apache2 state=restarted

_restart apache2 ne sera appelé que s'il y a eu un changement avec apache module_
_si il est triggered 2 fois, il ne sera lancer qu'une seule fois à la fin des tasks_



### module copy (files)

---
- hosts: webserver
  become: true
  tasks:
    - name: install web components
      apt: name={{item}} state=present update_cache=yes
      with_items:
        - apache2
        - libapache2-mod-wsgi
        - python-pip
        - python-virtualenv
 
    - name: ensure apache2 started
      service: name=apache2 state=started enabled=yes

    - name: ensure mod_wsgi enabled
      apache_module: state=present name=wsgi
      notify: restart apache2

     - name: copy demo app
       **copy**: src=demo/app/ dest=/var/www/demo mode=0755
       notify: restart apache2

    - name: copy apache virtual host config
      **copy**: src=demo/app/demo.conf dest=/etc/apache2/sites-availables
       notify: restart apache2       

  handlers:
    - name: restart apache2
      service: name=apache2 state=restarted


_si on met demo/app/ c'est pour copier le dossier + contenu_
_si on met demo/app c'est pour copier uniquement le contenu_


_mode défini la permission, voir le lien_
[file permissions](https://www.guru99.com/file-permissions.html)

##  module pip (package manager for python)

---
- hosts: webserver
  become: true
  tasks:
    - name: install web components
      apt: name={{item}} state=present update_cache=yes
      with_items:
        - apache2
        - libapache2-mod-wsgi
        - python-pip
        - python-virtualenv
 
    - name: ensure apache2 started
      service: name=apache2 state=started enabled=yes

    - name: ensure mod_wsgi enabled
      apache_module: state=present name=wsgi
      notify: restart apache2

     - name: copy demo app
       copy: src=demo/app/ dest=/var/www/demo mode=0755
       notify: restart apache2

    - name: copy apache virtual host config
      copy: src=demo/app/demo.conf dest=/etc/apache2/sites-availables
       notify: restart apache2       

     - name: steup python virtualenv
       **pip**: requirements=/var/www/demo/requirement.txt virtualenv=/var/www/demo/.venv
       notify: restart apache2

  handlers:
    - name: restart apache2
      service: name=apache2 state=restarted



## module file


---
- hosts: webserver
  become: true
  tasks:
    - name: install web components
      apt: name={{item}} state=present update_cache=yes
      with_items:
        - apache2
        - libapache2-mod-wsgi
        - python-pip
        - python-virtualenv
 
    - name: ensure apache2 started
      service: name=apache2 state=started enabled=yes

    - name: ensure mod_wsgi enabled
      apache_module: state=present name=wsgi
      notify: restart apache2

     - name: copy demo app
       copy: src=demo/app/ dest=/var/www/demo mode=0755
       notify: restart apache2

     - name: copy apache virtual host config
       copy: src=demo/app/demo.conf dest=/etc/apache2/sites-availables mode=0755
       notify: restart apache2       

     - name: steup python virtualenv
       pip: requirements=/var/www/demo/requirement.txt virtualenv=/var/www/demo/.venv
       notify: restart apache2
     
     - name: de-active default apache site
       **file**: **path**=/etc/apache2/sites-enable/000-default.conf  **state**=absent
       notify: restart apache2

     - name: activate demo apache site
       **file**: **src**=/etc/apache2/sites-available/demo.conf  **dest**=/etc/apache2/sites-enabled/demo.conf **state=link**
       notify: restart apache2
     
  handlers:
    - name: restart apache2
      service: name=apache2 state=restarted


_link est un synlink TODO _



## module template (files)


