This will explain how to use the Ansible Synchronize module and also a bit about rsync.

The below playbook task is a pull example, to pull data from server.company.com to the server where the play is running.

>  - name: Synchronize test content 
    synchronize:
      mode: pull
      src: rsync://server.company.com/data
      dest: /var/lib/docker/volumes/wordpress_prod_html/_data
      recursive: yes
      delete: yes
    delegate_to: "{{ inventory_hostname }}"> 

The trick with rsyncd is the path in the "src:" statement, the path on "server.company.com" is not /data.

The real path on the source side is "/var/lib/docker/volumes/wordpress_test_html/_data"

Rsync has a concept of rsync://<servername>/<module_name>

The module name "data" is defined in the source servers "server.company.com" `/etc/rsyncd.conf` file.

`[data]
path = /var/lib/docker/volumes/wordpress_test_html/_data`

The Ansible "delegate_to:" statement references the server where the play is running, though I have opted to use the Ansible  "{{ inventory_hostname }}" variable. As this variable is the hostname as defined in the ansible hosts file.
