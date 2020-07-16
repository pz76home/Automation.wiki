Ansible command line method via /etc/ansible/group_vars/<groupname>.yml

`ansible_user: .\Administrator
ansible_password: realpassword
ansible_port: 5986
ansible_connection: winrm
ansible_winrm_transport: ntlm
ansible_winrm_server_cert_validation: ignore`

Ansible awx method, create a Machine credential with a password. Then create a group in the inventory and bind your hosts to that group. Add the below to the group vars.
 
`ansible_port: 5986
ansible_connection: winrm
ansible_winrm_transport: ntlm
ansible_winrm_server_cert_validation: ignore`

