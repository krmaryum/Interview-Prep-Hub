# Ansible — Combined Flashcards (40)

**Prepared by:** Muhammad Khalid Khan · **Subject:** Ansible · Beginner → Intermediate → Advanced · Checked 30 Nov 2026

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

Interactive version (flip cards + quiz): [Ansible-Combined-Flashcards.html](Ansible-Combined-Flashcards.html)


## Beginner

### 1. What is Ansible mainly used for?

*Ansible zyada tar kis kaam ke liye use hota hai?*

Options: **A.** Application performance monitoring · **B.** Configuration management & automation · **C.** Container orchestration only · **D.** Source code version control

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Configuration management & automation

**Answer:** Open-source automation: configuration management, app deployment, orchestration, provisioning.

*Jawab:* Open-source automation: configuration management, app deployment, orchestration, provisioning.

</details>

### 2. Ansible's architecture is described as…

*Ansible ki architecture ko kya kehte hain?*

Options: **A.** Agent-based pull · **B.** Agentless (push over SSH) · **C.** Event-based · **D.** Master-slave with agents

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Agentless (push over SSH)

**Answer:** Agentless — push over SSH, no agent on managed nodes.

*Jawab:* Agentless — SSH par push, managed nodes par koi agent nahi.

</details>

### 3. Which file lists the hosts Ansible manages?

*Ansible jin hosts ko manage karta hai unki list kis file mein hoti hai?*

Options: **A.** Handler file · **B.** Inventory · **C.** Playbook · **D.** ansible.cfg

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Inventory

**Answer:** The inventory (INI/YAML file or dynamic plugin).

*Jawab:* Inventory (INI/YAML file ya dynamic plugin).

</details>

### 4. What are the two types of inventory?

*Inventory ki do types kaun si hain?*

Options: **A.** Core and extras · **B.** Local and remote · **C.** Public and private · **D.** Static and dynamic

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Static and dynamic

**Answer:** Static (fixed file) and dynamic (fetched by a plugin, e.g. aws_ec2).

*Jawab:* Static (fixed file) aur dynamic (plugin se, jaise aws_ec2).

</details>

### 5. In what format are playbooks written?

*Playbooks kis format mein likhe jate hain?*

Options: **A.** JSON only · **B.** Ruby DSL · **C.** XML · **D.** YAML

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. YAML

**Answer:** YAML — human-readable key-value format.

*Jawab:* YAML — human-readable key-value format.

</details>

### 6. What is idempotency?

*Idempotency kya hai?*

Options: **A.** Encrypting sensitive data · **B.** Running only tagged tasks · **C.** Running tasks in parallel · **D.** Same result on repeated runs; no change if already correct

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Same result on repeated runs; no change if already correct

**Answer:** Running the same playbook again makes no change if the system is already in the desired state.

*Jawab:* Wahi playbook dobara chalane se koi change nahi hota agar system pehle se desired state mein ho.

</details>

### 7. Default port Ansible uses to connect to Linux hosts?

*Linux hosts se connect hone ke liye Ansible ka default port?*

Options: **A.** 22 · **B.** 443 · **C.** 5986 · **D.** 80

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. 22

**Answer:** 22 (SSH).

*Jawab:* 22 (SSH).

</details>

### 8. What is the Ansible configuration file called?

*Ansible configuration file ka naam kya hai?*

Options: **A.** ansible.cfg · **B.** ansible.yml · **C.** config.json · **D.** hosts.cfg

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. ansible.cfg

**Answer:** ansible.cfg (search: ANSIBLE_CONFIG → ./ → ~/.ansible.cfg → /etc/ansible/).

*Jawab:* ansible.cfg (talash: ANSIBLE_CONFIG → ./ → ~/.ansible.cfg → /etc/ansible/).

</details>

### 9. What does 'become' do?

*'become' kya karta hai?*

Options: **A.** Changes the inventory · **B.** Encrypts a file · **C.** Privilege escalation (sudo) · **D.** Restarts a service

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Privilege escalation (sudo)

**Answer:** Privilege escalation — run tasks as another user, usually root via sudo.

*Jawab:* Privilege escalation — tasks ko doosre user (aksar sudo se root) ke tor par chalana.

</details>

### 10. Correct ad hoc command to test connectivity to all hosts?

*Saare hosts ki connectivity test karne ki sahi ad hoc command?*

Options: **A.** ansible -vault ping · **B.** ansible all -m ping · **C.** ansible ping --all · **D.** ansible-playbook ping all

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. ansible all -m ping

**Answer:** ansible all -m ping

*Jawab:* ansible all -m ping

</details>

### 11. Current minimum control-node Python for ansible-core 2.20/2.21?

*ansible-core 2.20/2.21 ke liye control node par kam az kam Python?*

Options: **A.** Python 2.6 · **B.** Python 2.7 · **C.** Python 3.12 · **D.** Python 3.6

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Python 3.12

**Answer:** Python 3.12 (supported 3.12–3.14). Python 2.6 is long obsolete.

*Jawab:* Python 3.12 (3.12–3.14 supported). Python 2.6 bohot purana ho chuka.

</details>

### 12. What is Ansible Tower called today?

*Ansible Tower ko aaj kya kehte hain?*

Options: **A.** Ansible Galaxy · **B.** Ansible Vault · **C.** Automation controller (in AAP) · **D.** ansible-navigator

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Automation controller (in AAP)

**Answer:** Automation controller, part of Red Hat Ansible Automation Platform (upstream: AWX).

*Jawab:* Automation controller, Red Hat Ansible Automation Platform ka hissa (upstream: AWX).

</details>

### 13. Ansible vs Terraform — main difference?

*Ansible aur Terraform mein asal farq?*

Options: **A.** Ansible provisions, Terraform configures · **B.** Both only provision · **C.** Terraform is agentless, Ansible is agent-based · **D.** Terraform provisions, Ansible configures

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Terraform provisions, Ansible configures

**Answer:** Terraform provisions infrastructure; Ansible configures servers and deploys apps.

*Jawab:* Terraform infrastructure banata hai; Ansible servers configure aur apps deploy karta hai.

</details>

### 14. What does FQCN stand for (e.g. ansible.builtin.copy)?

*FQCN ka matlab kya hai (jaise ansible.builtin.copy)?*

Options: **A.** File Quick Copy Name · **B.** Final Queue Control Node · **C.** Full Query Config Notation · **D.** Fully Qualified Collection Name

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Fully Qualified Collection Name

**Answer:** Fully Qualified Collection Name — namespace.collection.module.

*Jawab:* Fully Qualified Collection Name — namespace.collection.module.

</details>


## Intermediate

### 15. What are roles used for?

*Roles kis liye use hote hain?*

Options: **A.** Define inventory groups only · **B.** Encrypt passwords · **C.** Gather facts · **D.** Organise reusable components

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Organise reusable components

**Answer:** To organise playbooks into reusable components (tasks, handlers, templates, vars, defaults, files).

*Jawab:* Playbooks ko reusable components (tasks, handlers, templates, vars, defaults, files) mein organise karne ke liye.

</details>

### 16. When does a handler run?

*Handler kab chalta hai?*

Options: **A.** Before every task · **B.** On every playbook run · **C.** Only in check mode · **D.** Only when notified by a changed task

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Only when notified by a changed task

**Answer:** Only when notified by a task that reported 'changed' — once, at the end of the play.

*Jawab:* Sirf tab jab 'changed' wala task notify kare — play ke aakhir mein ek dafa.

</details>

### 17. What does 'register' do?

*'register' kya karta hai?*

Options: **A.** Adds a role to Galaxy · **B.** Registers a handler · **C.** Registers a host in inventory · **D.** Stores task output in a variable

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Stores task output in a variable

**Answer:** Saves a task's output into a variable.

*Jawab:* Task ka output ek variable mein save karta hai.

</details>

### 18. import_tasks vs include_tasks?

*import_tasks vs include_tasks?*

Options: **A.** Both dynamic · **B.** No difference · **C.** import dynamic, include static · **D.** import static, include dynamic

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. import static, include dynamic

**Answer:** import = static (parse time); include = dynamic (run time).

*Jawab:* import = static (parse time); include = dynamic (run time).

</details>

### 19. Which module gathers facts?

*Facts kaun sa module gather karta hai?*

Options: **A.** debug · **B.** facts · **C.** gather · **D.** setup

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. setup

**Answer:** The setup module.

*Jawab:* Setup module.

</details>

### 20. What does delegate_to do?

*delegate_to kya karta hai?*

Options: **A.** Delegates sudo rights · **B.** Delegates vault passwords · **C.** Runs a task on another specific host · **D.** Runs the task on all hosts

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Runs a task on another specific host

**Answer:** Runs one task on a different specific host (e.g. load balancer, localhost).

*Jawab:* Ek task ko kisi doosre khaas host par chalata hai (jaise load balancer, localhost).

</details>

### 21. Run only tasks tagged 'git'?

*Sirf 'git' tag wale tasks kaise chalayen?*

Options: **A.** --limit git · **B.** --only git · **C.** --skip-tags git · **D.** --tags git

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. --tags git

**Answer:** ansible-playbook site.yml --tags git

*Jawab:* ansible-playbook site.yml --tags git

</details>

### 22. Which module supports pipes and redirection?

*Kaun sa module pipes aur redirection support karta hai?*

Options: **A.** command · **B.** copy · **C.** raw only · **D.** shell

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. shell

**Answer:** shell (command runs without a shell).

*Jawab:* shell (command baghair shell ke chalta hai).

</details>

### 23. Templating engine used by Ansible?

*Ansible kaun sa templating engine use karta hai?*

Options: **A.** ERB · **B.** Handlebars · **C.** Jinja2 · **D.** Mustache

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Jinja2

**Answer:** Jinja2 (template module, .j2 files).

*Jawab:* Jinja2 (template module, .j2 files).

</details>

### 24. Encrypt a single variable with Vault?

*Vault se akela variable kaise encrypt karein?*

Options: **A.** ansible encrypt -v · **B.** ansible-galaxy encrypt · **C.** ansible-vault create_var · **D.** ansible-vault encrypt_string

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. ansible-vault encrypt_string

**Answer:** ansible-vault encrypt_string 'value' --name 'var'

*Jawab:* ansible-vault encrypt_string 'value' --name 'var'

</details>

### 25. Hide a task's secret output even with -v?

*-v ke saath bhi task ka secret output kaise chhupayen?*

Options: **A.** hide: true · **B.** no_log: true · **C.** silent: yes · **D.** verbose: false

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. no_log: true

**Answer:** no_log: true

*Jawab:* no_log: true

</details>

### 26. Dry run a playbook and show file differences?

*Playbook ka dry run aur files ka farq kaise dekhein?*

Options: **A.** --check --diff · **B.** --dry --show · **C.** --plan · **D.** --syntax-check only

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. --check --diff

**Answer:** --check --diff

*Jawab:* --check --diff

</details>

### 27. Install nginx only on Amazon Linux among 50 servers?

*50 servers mein se sirf Amazon Linux par nginx?*

Options: **A.** Facts + when on distribution · **B.** Use delegate_to · **C.** Use no_log · **D.** Use serial: 1

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Facts + when on distribution

**Answer:** Gather facts + when: ansible_facts['distribution'] == 'Amazon'

*Jawab:* Facts gather + when: ansible_facts['distribution'] == 'Amazon'

</details>

### 28. Role defaults vs role vars priority?

*Role defaults vs role vars ki priority?*

Options: **A.** Both equal · **B.** defaults highest · **C.** defaults lowest, vars high · **D.** vars lowest

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. defaults lowest, vars high

**Answer:** defaults = lowest; vars = high.

*Jawab:* defaults = sab se kam; vars = zyada.

</details>

### 29. Which variables always win in precedence?

*Precedence mein kaun se variables hamesha jeet-te hain?*

Options: **A.** Extra vars (-e) · **B.** Facts · **C.** Inventory vars · **D.** Role defaults

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Extra vars (-e)

**Answer:** Extra vars passed with -e.

*Jawab:* -e se diye gaye extra vars.

</details>

### 30. Is 'AskPass' a module? What is its default?

*Kya 'AskPass' module hai? Default kya hai?*

Options: **A.** Module, default false · **B.** Module, default true · **C.** Plugin, default true · **D.** Setting, default false

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Setting, default false

**Answer:** No — it's the ask_pass setting / --ask-pass (-k); default false.

*Jawab:* Nahi — yeh ask_pass setting / --ask-pass (-k) hai; default false.

</details>


## Advanced

### 31. What does serial control?

*serial kya control karta hai?*

Options: **A.** Batch size per run (rolling) · **B.** Number of forks · **C.** SSH timeout · **D.** Task order

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Batch size per run (rolling)

**Answer:** How many hosts the play runs on per batch — used for rolling updates.

*Jawab:* Har batch mein kitne hosts par play chale — rolling updates ke liye.

</details>

### 32. Default execution strategy?

*Default execution strategy kaun si hai?*

Options: **A.** free · **B.** host_pinned · **C.** linear · **D.** parallel

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. linear

**Answer:** linear (others: free, host_pinned, debug).

*Jawab:* linear (doosri: free, host_pinned, debug).

</details>

### 33. async: 600, poll: 0 means…

*async: 600, poll: 0 ka matlab…*

Options: **A.** Background, fire and forget · **B.** Poll every 600 s · **C.** Retry 600 times · **D.** Wait 600 s before start

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Background, fire and forget

**Answer:** Run in background up to 600 s, don't wait (fire and forget); check later with async_status.

*Jawab:* Background mein 600 s tak chalao, intezar mat karo; baad mein async_status se check.

</details>

### 34. Reduce SSH overhead in ansible.cfg?

*ansible.cfg mein SSH overhead kaise kam karein?*

Options: **A.** forks = 1 · **B.** gather_facts = true · **C.** host_key_checking = true · **D.** pipelining = True

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. pipelining = True

**Answer:** pipelining = True (plus ControlPersist).

*Jawab:* pipelining = True (saath ControlPersist).

</details>

### 35. Try / catch / finally in Ansible?

*Ansible mein try / catch / finally?*

Options: **A.** block / rescue / always · **B.** pre_tasks / tasks / post_tasks · **C.** try / except / finally · **D.** when / else / end

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. block / rescue / always

**Answer:** block / rescue / always.

*Jawab:* block / rescue / always.

</details>

### 36. AWS dynamic inventory plugin and file-name rule?

*AWS dynamic inventory plugin aur file naam ka usool?*

Options: **A.** amazon.aws.aws_ec2, *aws_ec2.yml · **B.** aws_inventory.ini · **C.** community.aws.ec2_dyn · **D.** ec2.py script only

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. amazon.aws.aws_ec2, *aws_ec2.yml

**Answer:** amazon.aws.aws_ec2; file must end with aws_ec2.yml; needs boto3 + credentials.

*Jawab:* amazon.aws.aws_ec2; file ka naam aws_ec2.yml par khatam; boto3 + credentials chahiye.

</details>

### 37. Module to launch EC2 instances today?

*Aaj EC2 instances launch karne ka module?*

Options: **A.** amazon.aws.ec2_instance · **B.** aws_ec2 · **C.** community.aws.ec2_start · **D.** ec2

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. amazon.aws.ec2_instance

**Answer:** amazon.aws.ec2_instance (old 'ec2' module was removed).

*Jawab:* amazon.aws.ec2_instance (purana 'ec2' module hata diya gaya).

</details>

### 38. Reach private servers through a bastion?

*Bastion ke zariye private servers tak kaise pohanchein?*

Options: **A.** ansible_port 22 · **B.** ansible_ssh_common_args ProxyJump · **C.** become_user bastion · **D.** delegate_to bastion

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. ansible_ssh_common_args ProxyJump

**Answer:** ansible_ssh_common_args with ProxyJump (-J) or ProxyCommand.

*Jawab:* ansible_ssh_common_args mein ProxyJump (-J) ya ProxyCommand.

</details>

### 39. Container image with ansible-core + collections + deps?

*ansible-core + collections + deps wali container image?*

Options: **A.** Callback plugin · **B.** Execution environment · **C.** Galaxy role · **D.** Inventory plugin

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Execution environment

**Answer:** Execution environment (built with ansible-builder, run with ansible-navigator).

*Jawab:* Execution environment (ansible-builder se banti, ansible-navigator se chalti).

</details>

### 40. Run automation automatically on alerts/webhooks?

*Alerts/webhooks par automation khud kaise chale?*

Options: **A.** Callback plugin · **B.** Event-Driven Ansible · **C.** ansible-pull · **D.** check mode

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Event-Driven Ansible

**Answer:** Event-Driven Ansible with rulebooks (sources, rules, actions).

*Jawab:* Event-Driven Ansible, rulebooks ke saath (sources, rules, actions).

</details>
