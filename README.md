# Kiểm tra SSH trước:
ansible all -i inventory.ini -m ping

# Triển khai cụm:
ansible-playbook -i inventory.ini site.yml