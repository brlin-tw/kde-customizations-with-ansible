---
# SPDX-License-Identifier: CC-BY-SA-4.0
# Copyright 2026 林博仁 <buo.ren.lin@gmail.com>
marp: true
lang: zh-TW
size: 16:9
paginate: true
math: mathjax
style: |
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  rt {
    font-size: 10pt;
  }
---

<div class="columns">
<div>

# 使用 Ansible 維護 KDE 桌面環境的偏好設定

減少 KDE 桌面環境的設定維護成本

林博仁 &lt;<https://brlin.me>&gt;  
Ubuntu 台灣社群成員

</div>
<div>

![Banner image](images/banner-0.5x.jpg)

</div>
</div>

<https://brlin.gitlab.io/kde-customizations-with-ansible>

---

## ~~（天窗的）~~ 演講稿跟可以自己一起操作的檔案

```bash
git clone https://gitlab.com/brlin/kde-customizations-with-ansible.git
cd kde-customizations-with-ansible
```

---

## Ansible 是什麼？

<div class="columns">
<div>

* Red Hat 公司推出的<ruby>設定管理<rp>(</rp><rt>configuration management</rt><rp>)</rp></ruby>工具
* 可用來<ruby>開通<rp>(</rp><rt>provision</rt><rp>)</rp></ruby>、<ruby>部署<rp>(</rp><rt>deploy</rt><rp>)</rp></ruby>、<ruby>設定<rp>(</rp><rt>configure</rt><rp>)</rp></ruby>跟<ruby>維運<rp>(</rp><rt>operate</rt><rp>)</rp></ruby>網路服務、設備甚至是雲端基礎建設
* 只要目標環境有 Python，就可以使用 Ansible 進行管理
* <ruby>免代理<rp>(</rp><rt>agentless</rt><rp>)</rp></ruby>架構：目標環境不需要安裝額外的代理程式
* RHCE 證照會考

[Introduction to Ansible — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.html)
</div>
<div>

![Ansible community mark](images/Ansible-Community-Mark-Black.svg)

</div>
</div>

---

## 為什麼要使用 Ansible？

* 維持<ruby>冪等性<rp>(</rp><rt>idempotence</rt><rp>)</rp></ruby>：同樣的操作重覆執行，結果不會改變
* 高度的可移植性：同一份劇本可以在不同的環境中使用
* 使用易讀易寫的 YAML 標記語言：降低學習成本與維護難度

---

## 兩個角色

<div class="columns">
<div>

* <ruby>控制節點<rp>(</rp><rt>control node</rt><rp>)</rp></ruby>：
    + 執行 Ansible 軟體
* <ruby>受管節點<rp>(</rp><rt>managed node</rt><rp>)</rp></ruby>：
    + 要進行設定的（多個）目標環境
    + 被控制節點透過 SSH 或其他方式連入執行任務
    + 需有 Python 2/3 執行環境

</div>
<div>

![Control node and managed nodes](images/control-node-and-managed-nodes.0.5x.jpg)

</div>
</div>

---

## 先決條件

* 安裝 Ansible  
  `pipx install --include-deps ansible`
* Ansible <ruby>控制節點<rp>(</rp><rt>control node</rt><rp>)</rp></ruby>必須能連上<ruby>受管節點<rp>(</rp><rt>managed node</rt><rp>)</rp></ruby>
* <ruby>受管節點<rp>(</rp><rt>managed node</rt><rp>)</rp></ruby>的系統管理權限？

[Installing Ansible — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)

---

## Ansible 基本概念

* <ruby>劇<rp>(</rp><rt>play</rt><rp>)</rp></ruby>：一個<ruby>劇本<rp>(</rp><rt>playbook</rt><rp>)</rp></ruby>中定義的操作單位，包含要操作的<ruby>主機群組<rp>(</rp><rt>資料庫伺服器</rt><rp>)</rp></ruby>與<ruby>任務清單<rp>(</rp><rt>安裝 MariaDB⋯⋯</rt><rp>)</rp></ruby>
* <ruby>劇本<rp>(</rp><rt>playbook</rt><rp>)</rp></ruby>：使用 YAML 撰寫的自動化操作檔案，包含一個或多個<ruby>劇<rp>(</rp><rt>play</rt><rp>)</rp></ruby>
* <ruby>任務<rp>(</rp><rt>task</rt><rp>)</rp></ruby>：在<ruby>受管節點<rp>(</rp><rt>managed node</rt><rp>)</rp></ruby>上執行的單一操作，通常會呼叫某個<ruby>模組<rp>(</rp><rt>module</rt><rp>)</rp></ruby>
* <ruby>模組<rp>(</rp><rt>module</rt><rp>)</rp></ruby>：Ansible 內建或由第三方提供的功能單位，用來執行特定操作，例如檢查連線、安裝軟體包等

[Ansible concepts — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/getting_started/basic_concepts.html)  
[Index of all Modules — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/index_module.html)

---

## 可重複使用 Ansible 資源

很多東西不用再重造輪子：

* <ruby>角色<rp>(</rp><rt>role</rt><rp>)</rp></ruby>：將一主題相關的 <ruby>任務<rp>(</rp><rt>task</rt><rp>)</rp></ruby>、<ruby>變數<rp>(</rp><rt>variable</rt><rp>)</rp></ruby>、<ruby>模板<rp>(</rp><rt>template</rt><rp>)</rp></ruby>等組織在一起，方便重複使用
* <ruby>集合<rp>(</rp><rt>collection</rt><rp>)</rp></ruby>：Ansible <ruby>模組<rp>(</rp><rt>module</rt><rp>)</rp></ruby>、<ruby>角色<rp>(</rp><rt>role</rt><rp>)</rp></ruby>等資源的集合，方便管理與散布

[Roles — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html)  
[Ansible collections | Ansible documentation](https://docs.ansible.com/collections.html)  
[Ansible Galaxy - Welcome to Galaxy](https://galaxy.ansible.com/)

---

## <ruby>設備清單<rp>(</rp><rt>inventory</rt><rp>)</rp></ruby>

```ini
# INI
managed-node ansible_host=192.168.1.100 ansible_port=22 ansible_user=superuser ansible_password=P@$$w0rd ansible_become_password=P@$$w0rd
```

```yaml
# YAML
all:
  hosts:
    managed-node:
      ansible_host: 192.168.1.100
      ansible_port: 22
      ansible_user: superuser
      ansible_password: P@$$w0rd
      ansible_become_password: P@$$w0rd
```

[How to build your inventory — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)

---

## ping

![Ping result(success)](images/ping-result-fs8.png)

[ansible.builtin.ping module – Try to connect to host, verify a usable python and return pong on success — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ping_module.html)

---

## ping failed

![Ping result(failed)](images/ping-result-failed-fs8.png)

---

## 執行 Ansible 的兩種方式

* <ruby>臨時<rp>(</rp><rt>ad-hoc</rt><rp>)</rp></ruby> 指令：直接在命令列對<ruby>受管節點<rp>(</rp><rt>managed node</rt><rp>)</rp></ruby>執行單一 Ansible <ruby>模組<rp>(</rp><rt>module</rt><rp>)</rp></ruby>操作
* 使用 `ansible-playbook` 命令執行包含多個模組呼叫的自動化劇本檔案

[Introduction to ad hoc commands — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/command_guide/intro_adhoc.html)  
[Ansible playbooks — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)

---

## 設計 Ansible 自動化劇本

```yaml
- name: 確保 Ansible 的受管節點(managed node)都是可存取的
  hosts: all
  tasks:
    - name: 確認控制節點可連入受管節點，且受管節點有 Python 執行環境
      ansible.builtin.ping:
```

```yaml
- name: 確保 Ansible 的受管節點(managed node)都是可存取的
  hosts: all
  tasks:
    - name: 確認控制節點可連入受管節點，且受管節點有 Python 執行環境
      ping:
```

[Ansible playbooks — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)

---

## <ruby>事實變數<rp>(</rp><rt>facts variables</rt><rp>)</rp></ruby>

```text
$ ansible -i inventory.yml -m setup all | head --lines=15
kde-customization-demo | SUCCESS => {
    "ansible_facts": {
        "ansible_all_ipv4_addresses": [
            "192.168.56.103",
            "10.0.2.15"
        ],
        "ansible_all_ipv6_addresses": [
            "fe80::931c:588e:241f:e9f0",
            "fd17:625c:f037:2:a00:27ff:fe5f:e312",
            "fe80::a00:27ff:fe5f:e312"
        ],
        "ansible_apparmor": {
            "status": "enabled"
        },
        "ansible_architecture": "x86_64",
```

[Discovering variables: facts and magic variables — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html#information-about-ansible-magic-variables)

---

## 範例：客製 KDE 全域佈景主題

```yaml
- name: 設定 Breeze Dark KDE 全域佈景主題
  hosts: all
  tasks:
    - name: 設定 Breeze Dark KDE 全域佈景主題
      environment:
        # 設定環境變數以便在無圖形介面模式下成功執行 KDE 命令
        QT_QPA_PLATFORM: offscreen
      ansible.builtin.command: lookandfeeltool --apply org.kde.breezedark.desktop
```

[ansible.builtin.command module – Execute commands on targets — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/command_module.html)  
[ansible.builtin.shell module – Execute shell commands on targets — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/shell_module.html)

---

## 範例：改用 Plastik KWin 視窗裝飾

```yaml
- name: 設定使用 Plastik KWin 視窗裝飾
  hosts: all
  tasks:
    - name: 設定使用 Plastik KWin 視窗裝飾
      community.general.kdeconfig:
        path: ~/.config/kwinrc
        values:
          - group: org.kde.kdecoration2
            key: library
            value: org.kde.kwin.aurorae
          - group: org.kde.kdecoration2
            key: theme
            value: kwin4_decoration_qml_plastik
```

[community.general.kdeconfig module – Manage KDE configuration files — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/community/general/kdeconfig_module.html)

---

## 範例：啟用「<ruby>擺動視窗<rp>(</rp><rt>wobbly window</rt><rp>)</rp></ruby>」桌面效果

```yaml
- name: 啟用「擺動視窗」KWin 桌面效果
  hosts: all
  tasks:
    - name: 啟用「擺動視窗」KWin 桌面效果
      community.general.kdeconfig:
        path: ~/.config/kwinrc
        values:
          - group: Plugins
            key: wobblywindowsEnabled
            bool_value: true
```

[community.general.kdeconfig module – Manage KDE configuration files — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/community/general/kdeconfig_module.html)

---

## 範例：禁用 KDE 單擊滑鼠主要按鍵會開啟檔案之行為

```yaml
- name: 禁用 KDE 單擊滑鼠主要按鍵會開啟檔案之行為
  hosts: all
  tasks:
    - name: 禁用 KDE 單擊滑鼠主要按鍵會開啟檔案之行為
      community.general.kdeconfig:
        path: ~/.config/kdeglobals
        values:
          - group: KDE
            key: SingleClick
            bool_value: false
```

[community.general.kdeconfig module – Manage KDE configuration files — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/community/general/kdeconfig_module.html)

---

## 範例：預設啟用 Kate 編輯器的「檔案系統瀏覽器」可接入元件

```yaml
- name: 啟用 Kate 編輯器的「檔案系統瀏覽器」可接入元件
  hosts: all
  tasks:
    - name: 確保 Kate 資料目錄存在
      become: false
      ansible.builtin.file:
        path: ~/.local/share/kate
        state: directory
        mode: '0755'

    - name: 啟用 Kate 編輯器的「檔案系統瀏覽器」可接入元件
      become: false
      community.general.kdeconfig:
        path: ~/.local/share/kate/anonymous.katesession
        values:
          - group: Kate Plugins
            key: katefilebrowserplugin
            value: true
```

---

## 範例：客製 Dolphin 的工具列項目(1)

```yaml
- name: 新增「上一層目錄」Dolphin 工具列圖示
  hosts: all
  tasks:
    - name: 安裝執行自動化劇本所需依賴軟體
      become: true # 使用系統管理權限執行
      ansible.builtin.package:
        name: python3-lxml
```

[ansible.builtin.package module – Generic OS package manager — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/package_module.html)  
[ansible.builtin.apt module – Manages apt-packages — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/apt_module.html)  
[ansible.builtin.dnf module – Manages packages with the dnf package manager — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/dnf_module.html)

---

## 範例：客製 Dolphin 的工具列項目(2)

```yaml
    - name: 檢查 Dolphin 使用者介面設定檔是否存在
      register: dolphinui_config_presence_raw
      ansible.builtin.stat:
        path: ~/.local/share/kxmlgui5/dolphin/dolphinui.rc

    - name: 確保 Dolphin 的 kxmlgui 設定檔所在目錄存在
      when: not dolphinui_config_presence_raw.stat.exists
      ansible.builtin.file:
        path: ~/.local/share/kxmlgui5/dolphin
        state: directory
        mode: '0755'
```

[ansible.builtin.stat module – Retrieve file or file system status — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/stat_module.html)  
[ansible.builtin.file module – Manage files and file properties — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html)

---

## 範例：客製 Dolphin 的工具列項目(3)

```yaml
    - name: |
        如果既有的 Dolphin 使用者介面設定檔不存在，則安裝一個（舊版的）
        Dolphin UI 設定檔作為範本
      when: not dolphinui_config_presence_raw.stat.exists
      ansible.builtin.copy:
        src: kxmlgui5/dolphin/dolphinui.rc
        dest: ~/.local/share/kxmlgui5/dolphin/dolphinui.rc
        mode: '0644'
```

[ansible.builtin.copy module – Copy files to remote locations — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html)  
[ansible.builtin.template module – Template a file out to a target host — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html)

---

## 範例：客製 Dolphin 的工具列項目(4)

```yaml
    - name: 檢查「回到上一層目錄」工具列選項是否已經存在
      register: go_up_toolbar_action_count
      community.general.xml:
        path: ~/.local/share/kxmlgui5/dolphin/dolphinui.rc
        xpath: '/gui/ToolBar[@name="mainToolBar"]/Action[@name="go_up"]'
        count: true

    - name: 新增「回到上一層目錄」工具列選項到 Dolphin 檔案管理員的主工具列
      when: go_up_toolbar_action_count.count == 0
      community.general.xml:
        path: ~/.local/share/kxmlgui5/dolphin/dolphinui.rc
        xpath: '/gui/ToolBar[@name="mainToolBar"]/Action[@name="go_back"]'
        insertafter: true
        add_children:
          - Action:
              name: go_up
```

[community.general.xml module – Manage bits and pieces of XML files or strings — Ansible Community Documentation](https://docs.ansible.com/projects/ansible/latest/collections/community/general/xml_module.html)

---

## Live demo?

```bash
ansible-playbook playbooks/apply-all-customizations.yml
```

---

## BEFORE

![套用客製化之前的樣子](images/before-applying-customization-fs8.png)

---

## AFTER

![套用客製化之後的樣子](images/after-applying-customization-fs8.png)

---

## 參考資料

* [林博仁 Buo-ren Lin / OS customizations of Buo-ren Lin · GitLab](https://gitlab.com/brlin/brlin-os-customizations)  
  我自己的作業系統客製 Ansible 自動化劇本
* [Learn - yaml.info](https://www.yaml.info/learn/index.html)  
  說明 YAML 序列(sequence)與映射(mapping)的基本語法
