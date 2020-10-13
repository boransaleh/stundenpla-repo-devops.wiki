
<p><time datetime="2020-10-12" /> </p>
<hr />
<h3>Selbst&auml;ndige Entwicklung und Umsetzung eines webbasierten Stundenplantools mit Symfony Framework und einem DevOps Verfahren.</h3>
<p><strong>Die folgenden Programmiersprachen und DevOps tools wurden bei diesem Projekt verwendet:</strong></p>
<ul>
<li>
<p><strong>Kubernetes</strong>: Container-orchestration system.</p></li>
<li>
<p><strong>Docker</strong>: Container runtime engine.</p></li>
<li>
<p><strong>Ansible</strong>: Infrastruktur&nbsp;&amp; code deployments Automatisierung.</p></li>
<li>
<p><strong>Vagrant</strong>: Erstellung und Verwaltung von VMs.</p></li>
<li>
<p><strong>VirtualBox</strong>: Kubernetes cluster Erstellung.</p></li>
<li>
<p><strong>Github </strong>und <strong>Bitbucket</strong> : Versionsverwaltungssystems.</p></li>
<li>
<p><strong>PHP7</strong>, <strong>Bootstrap3</strong>, <strong>HTML</strong>, und <strong>Jquery</strong>.</p></li>
<li>
<p><strong>Nginx: </strong>Webserver.</p></li>
<li>
<p><strong>Mysql5.6.48: </strong>Datenbank.</p></li></ul><ac:structured-macro ac:name="tip" ac:schema-version="1" ac:macro-id="bb39720b-368f-4c25-838e-d18d83e13293"><ac:rich-text-body>
<p>Code Repository:</p>
<ul>
<li>
<p>DevOps source-code:  <a href="https://github.com/boransaleh/devops-project.git" data-card-appearance="inline">https://github.com/boransaleh/devops-project.git</a> </p></li></ul></ac:rich-text-body></ac:structured-macro>
<hr />
<h1>Projektkonzept und Architektur</h1>
<p /><ac:image ac:align="left" ac:layout="align-start" ac:original-height="970" ac:original-width="1682" ac:width="448"><ri:attachment ri:filename="Bild1.png" ri:version-at-save="1" /></ac:image>
<p />
<p><strong>Die Installationsanleitung:</strong></p>
<p>Diese Anleitung ist nur f&uuml;r die Entwicklungsumgebung geeinigt.  </p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="f36ea78d-4e9a-4aa3-88fa-1393b7e2cfd6"><ac:rich-text-body>
<p>Um die Installation durchzuf&uuml;hren, m&uuml;ssen die folgenden Tools zuerst auf der Host Maschine bereitgestellt werden:</p>
<ul>
<li>
<p>Linux Betriebssystem (Centos7, Debian, Ubuntu) </p></li>
<li>
<p>Ansible 2.9.9</p></li>
<li>
<p>VirtualBox </p></li>
<li>
<p>Vagrant</p></li></ul></ac:rich-text-body></ac:structured-macro>
<ol>
<li>
<p> F&uuml;hren Sie den Befehl <code>vagrant up</code> in dem Verzeichnis <code>./ansible/</code> aus, um die K8S Cluster (1 Master Node und 2 Worker Nodes) zu erstellen. Die <code>Vagrantfile</code> Datei beinhaltet nicht nur die Konfiguration der VMs, sondern auch die der gesamten Pakete (K8s, Docker, usw.) die auf jeder Maschine bereitgestellt und konfiguriert werden m&uuml;ssen. </p></li></ol><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="39c453a0-f772-4232-8ee8-7cfdfab62cd4"><ac:rich-text-body>
<h3>Die folgenden Ansible Playbooks werden von Vagrant provisioniert:</h3>
<ul>
<li>
<p>Master Node &rarr; <code>./includes/configure-infrastructure/master-playbook.yml</code></p></li>
<li>
<p>Workers Node &rarr; <code>./includes/configure-infrastructure/node-playbook.yml</code></p></li>
<li>
<p>Jump Server &rarr; <code>./includes/configure-infrastructure/jump-server-configure.yml</code></p></li></ul>
<p /></ac:rich-text-body></ac:structured-macro><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="a39034ff-723c-4439-b475-d9cf16fc8c97"><ac:plain-text-body><![CDATA[IMAGE_NAME = "bento/ubuntu-16.04"
N = 2

Vagrant.configure("2") do |config|
    config.ssh.insert_key = false

    config.vm.provider "virtualbox" do |v|
        v.memory = 1024
        v.cpus = 2
    end


    config.vm.define "k8s-master" do |node|
                node.vm.box = IMAGE_NAME
                node.vm.network "private_network", ip: "192.168.50.10"
                node.vm.hostname = "k8s-master"
                node.vm.provider :virtualbox do |vb|
                          vb.customize ["modifyvm", :id, "--memory", "4096"]
                          vb.customize ["modifyvm", :id, "--cpus", "4"]
                      end
                node.vm.provision "ansible" do |ansible|
                    ansible.groups = {
                       'master-node' => ['k8s-master']
                    }
                    ansible.sudo = true
                    ansible.limit = 'all'
                    ansible.verbose = true
                    ansible.playbook = "./includes/configure-infrastructure/master-playbook.yml"
                    ansible.extra_vars = {
                        node_ip: "192.168.50.10",
                        ansible_sudo_pass: "1",
                    }
                end
            end

    config.vm.define "jump-server" do |node|
                            node.vm.box = "debian/stretch64"
                            node.vm.network "private_network", ip: "192.168.50.9"
                            node.vm.hostname = "jump-server"
                            node.vm.provider :virtualbox do |vb|
                                      vb.customize ["modifyvm", :id, "--memory", "1024"]
                                      vb.customize ["modifyvm", :id, "--cpus", "2"]
                                  end
                            node.vm.provision "ansible" do |ansible|
                                ansible.groups = {
                                   'server-node' => ['jump-server']
                                }
                                ansible.sudo = true
                                ansible.limit = 'all'
                                ansible.verbose = true
                                ansible.playbook = "./includes/configure-infrastructure/jump-server-configure.yml"
                                ansible.extra_vars = {
                                    node_ip: "192.168.50.9",
                                    ansible_sudo_pass: "1",
                                }
                  end
              end

    (1..N).each do |i|
        config.vm.define "node-#{i}" do |node|
            node.vm.box = IMAGE_NAME
            node.vm.network "private_network", ip: "192.168.50.#{i + 10}"
            node.vm.hostname = "node-#{i}"
            node.vm.provider :virtualbox do |vb|
                      vb.customize ["modifyvm", :id, "--memory", "4096"]
                      vb.customize ["modifyvm", :id, "--cpus", "4"]
                  end
            node.vm.provision "ansible" do |ansible|
                ansible.groups = {
                   'worker-nodes' => [node.vm.hostname]
                }
                ansible.sudo = true
                ansible.limit = 'all'
                ansible.verbose = true
                ansible.playbook = "./includes/configure-infrastructure/node-playbook.yml"
                ansible.extra_vars = {
                    node_ip: "192.168.50.#{i + 10}",
                }
            end
        end


    end
end]]></ac:plain-text-body></ac:structured-macro>
<p>2.  Docker images erstellen und in den Docker-Hub pushen (<strong>bereits vorhanden, zur Testung  jedoch optional durchf&uuml;hrbar</strong>)</p>
<p><code>ansible-playbook playbook-build-docker-images.yml  -i hosts.ini  --ask-vault-pass</code></p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="33d38ac3-dad9-4f81-bec9-6774f07f62f7"><ac:plain-text-body><![CDATA[---
- hosts: server-node
  become: true
  vars_files:
    - ./vars/vault.yml
  tasks:
    - include: ./includes/nginx/build_nginx_image.yml
    - include: ./includes/php/build_php_image.yml]]></ac:plain-text-body></ac:structured-macro>
<p>3.  Provisionieren Sie die Kubernetes Deployments und Services:</p>
<p><code>ansible-playbook playbook-expose-k8s.yml -i hosts.ini  --ask-vault-pass</code></p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="06309fa2-4dee-43bd-a812-a57e9900ad00"><ac:plain-text-body><![CDATA[---
- hosts: server-node
  vars_files:
    - ./vars/vault.yml
  roles:
   - nfs-provisioner
  tasks:
   - include: ./includes/kubernetes/mysql-service/mysql-service.yml
   - include: ./includes/kubernetes/stundenplan-service/stundenplan-service.yml]]></ac:plain-text-body></ac:structured-macro>
<p> 4. Pr&uuml;fen Sie, ob die Deployments, Pods und Services vollst&auml;ndig laufen.</p><ac:image ac:align="left" ac:layout="align-start" ac:original-height="708" ac:original-width="1051" ac:width="394"><ri:attachment ri:filename="Unbenannt.PNG" ri:version-at-save="1" /></ac:image>
<p>5.  &Ouml;ffnen Sie die Web Applikation unter <a href="http://any-worker-node-ip:stunden-plan-service-port">http://any-worker-node-ip:xxxx(stunden-plan-service-port</a>)</p><ac:image ac:align="left" ac:layout="align-start" ac:original-height="1001" ac:original-width="1916" ac:width="394"><ri:attachment ri:filename="stun.PNG" ri:version-at-save="1" /></ac:image>
<p />