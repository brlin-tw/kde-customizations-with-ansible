# 《使用 Ansible 維護 KDE 桌面環境的偏好設定》演說 演講稿

## 開場

大家早安，我是林博仁，今天要跟大家分享如何使用 Ansible 來維護 KDE 桌面環境的偏好設定。

## Ansible 是什麼？

Ansible 是由紅帽公司推出的<ruby>設定管理<rp>(</rp><rt>configuration management</rt><rp>)</rp></ruby>工具，它可以用來進行服務、網路設備甚至是雲端基礎建設的部署、設定跟維運。

在本次分享中，我們拿 Ansible 來進行 KDE 桌面環境的設定，這樣做的好處是即使未來重新安裝系統或更換電腦，也能快速地還原你桌面環境的各種偏好設定，減少重新設定環境的所需時間。

## 為什麼要使用 Ansible？

使用 Ansible 而非 Shell 腳本等手段來進行 KDE 桌面環境的設定，有幾個好處。

首先是維持冪等性(idempotence)，Ansible 內建許多模組支援安全地重複套用相同的設定到你的系統。不會像某些腳本可能第一次執行沒問題，但是再次執行就會爆掉或是產生像是設定檔中出現多行重複的設定行之類的副作用。

再來是高度的可移植性，Ansible 預設會自動偵測目標系統的環境並將其保存為一系列稱為 facts 的主機事實變數。透過這個變數我們可以快速地撰寫相容於 Debian 系、RedHat 系或其他類型 Linux 作業系統散布版之設定而不需要自己實作環境偵測的邏輯。

最後是 Ansible 的自動化劇本使用易讀易寫的 YAML 標記語言撰寫，一般使用者不需要具備深厚的程式設計背景就能上手與修改，降低了學習門檻，也方便多人的協作與版本控制。

## 兩個角色

使用 Ansible 你一定會遇到兩個主要的角色：control node 控制節點跟 managed node 受管節點。

Control node 控制節點，負責執行 Ansible 軟體

Managed node 受管節點，則是你主要要進行設定的目標環境，你可以自 control node 並透過 SSH 或其他方式連入多個 managed node 對它們進行設定。

Managed node 也可以同時兼任 control node，這樣就可以在同一台主機上用 Ansible 設定自己的環境，不過這種情況下沒辦法輕易地做到需要讓自己登出或重新開機這樣的操作。

## 先決條件

接下來我們來講使用 Ansible 來管理設定，需要先滿足哪些的條件。

首先，control node 控制節點上必須安裝 Ansible 軟體，安裝方式請參考[下面這個連結](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)的說明。以非 rolling release 的 Linux 作業系統散布版來說建議使用 pipx 之類的工具在 Python 虛擬環境中安裝最新版本的 Ansible，避免直接安裝到系統中造成系統的 Python 環境異常。

其次，managed node 受管節點必須要能夠被 control node 控制節點連入（通常是透過 SSH 連線，但是也可以同一台電腦兼任兩個角色自己設定自己）

如果你的設定涉及到需要受管節點系統管理權限的操作，你必須有受管節點的系統管理權限。

## 設計 inventory 設備清單

要使用 Ansible 對受管節點進行設定之前，我們需要先建立一個稱為 inventory 的設備清單檔案在其內定義受管節點以及連入它所需的必要設定。

這個檔案可以用類似 INI 或是 YAML 標記語言這兩種格式，因為 YAML 格式規模較大的環境可讀性還是很高的關係，建議直接使用 YAML 的格式來設計 inventory。

我們先建立一個名為 `inventory.yml` 的檔案，再用純文字文件編輯器打開它。

如果你是透過 SSH 連入受管節點的話你可以用 `ansible_host`、`ansible_port`、`ansible_user` 跟 `ansible_password` 的變數來指定連接受管節點 SSH 服務的主機地址、通訊埠號、使用者名稱與密碼。如果是使用密鑰驗證的方式連入受管節點，則可以使用 `ansible_ssh_private_key_file` 變數來指定 SSH 私鑰檔案的路徑。

如果你的受管節點需要透過 sudo 身份驗證才能獲得系統管理權限，你可以使用 `ansible_become_password` 變數來指定身份驗證所需的密碼（通常值跟 `ansible_password` 相同）。

如果你的受管節點跟控制節點在同一台主機上，你可以將 `ansible_connection` 設定為 `local`，這樣 Ansible 就會直接在本地主機進行設定，而不會透過 SSH 連線。

在檔案儲存好之後我們就可以開啟一個文字終端機軟體，把作業目錄切到這個資料夾之後，執行 `ansible -i inventory.yml -m ping all` 命令來測試 Ansible 是否可以正常地連進受管節點。有看到輸出綠色 OK 字樣基本上就代表 Ansible 可以正確連入受管節點，如果輸出紅色報錯訊息就需要檢查 inventory 設備清單或 SSH 連線的設定是否正確。

## 執行 Ansible 的兩種方式

Ansible 提供了兩種主要的執行方式：

一個是像剛剛那樣使用 `ansible` ad-hoc 臨時命令直接對受管節點執行單一模組，適合快速檢查或對多個受管節點執行單一操作，例如前面提到的 `ansible -i inventory.yml -m ping all`。
另一個是使用 `ansible-playbook` 命令執行包含多個模組呼叫的自動化劇本檔案。

## 設計 Ansible 自動化劇本

接下來我們來說明怎麼樣去設計 Ansible 自動化劇本。

Ansible 自動化劇本一樣是使用 YAML 標記語言撰寫的文字檔，裡面定義了要在受管節點上執行的任務、每個任務執行使用的模組以及模組相關的變數。

首先我們先把剛剛提到的 ping 操作轉換為一個 Ansible 自動化劇本。

這個劇本的內容如下，首先我們定義一個 YAML 序列(sequence)，每個序列項目代表一個劇本中的一個「劇(play)」。這個序列項目的資料類型是一個 YAML 映射(mapping)（也就是一般程式語言稱為「字典」）的鍵值對應格式，我們可以用 `name` 鍵指定這個劇的顯示名稱，用 `hosts` 鍵指定要操作的主機群組（這裡使用 `all` 這個虛擬值代表所有在設備清單中定義的受管節點），然後用 `tasks` 鍵定義要執行的任務列表，這個鍵的值一樣是一個 YAML 序列，每個項目都是一個任務，執行劇本的時候每個任務會從頭到尾依序執行。

每個任務同樣是字典的格式，我們可以用 `name` 鍵指定任務的顯示名稱，接著用模組名稱（也就是這邊的 `ansible.builtin.ping`）作為鍵，它的值是一個 YAML 字典，包含這個任務所呼叫之 Ansible 模組(module)的參數與引數來客製模組的行為。這裡所使用 `ansible.builtin.ping` 模組不需要帶任何參數，它的功能單純是檢查受管節點是否能夠順利連入。

剛剛我們在 ad-hoc 臨時命令中使用的 `ping` 模組名稱其實是 `ansible.builtin.ping` 的別名，建議在撰寫新的劇本時還是使用被我們稱為 FQCN 之完整的模組名稱。

## 變數

接下來我們來介紹 Ansible 劇本中可以使用的變數類型：

## 事實變數

Ansible 會自動收集受管節點的系統資訊，並將這些資訊保存為一系列稱為 facts 的主機事實變數。這些變數包含了受管節點的作業系統版本、網路介面、磁碟資訊等，讓我們可以在劇本中根據不同的環境條件來執行相應的任務。

我們可以試著執行 `ansible -i inventory.yml -m setup all | less` 命令來收集並列舉受管節點的主機事實變數，這個命令會在所有受管節點上執行 `ansible.builtin.setup` 模組，並將收集到的系統資訊輸出到終端機。

## Ansible 魔法變數

Ansible 魔法變數是 Ansible 自動提供的一些特殊變數，用來在自動化劇本中取得與其執行環境相關的資訊，例如目前執行的受管節點在 inventory 中的名稱、劇本檔案路徑、特定受管節點的特定設定值等等。

由於我們這次分享沒有用到這部份內容，我們不贅述這部份的細節。

## 範例：客製 KDE 全域佈景主題

可以順利連接到受管節點之後，接下來我們來寫一個劇本來將預設為淺色的 KDE 全域佈景主題改為深色的。

首先我們開啟 [playbooks/configure-breeze-dark-global-theme.yml 這個劇本檔](playbooks/configure-breeze-dark-global-theme.yml)，這邊我們可以看到我們在劇本中呼叫了 `ansible.builtin.command` 這個 Ansible 模組來在受管節點中執行命令。前面的 `environment` 字典可以設定模組執行時期的環境變數，那是讓原本需要在圖形操作環境中才能執行的命令可以正常運行才加的。

`ansible.builtin.command` 這個 Ansible 模組在執行命令的時候不會通過一個 shell 直譯器，這代表說像是星號之類由 shell 直譯器解讀的<ruby>檔名展開<rp>(</rp><rt>filename expansion</rt><rp>)</rp></ruby>語法將不會被解讀，如果你需要那樣的功能您可以改用 `ansible.builtin.shell` 模組來執行命令。投影片底下有放這兩個 Ansible 模組對應官方說明文件可以參考這些模組分別支援哪些參數、會回傳什麼資料以及常見的使用範例代碼可以參考。

## 範例：改用 Plastik KWin 視窗裝飾

接下來我們來看怎麼用 Ansible 劇本將 KWin 視窗管理員的視窗裝飾改為比較接近 Windows 作業系統風格的 Plastik 視窗裝飾。

我們這邊使用了 `community.general.kdeconfig` 這個社群維護的模組來編輯 KDE 的設定檔，我們只需要指定要修改的 KDE 設定檔路徑，以及要修改的設定值的所屬選項群組、鍵名和數值即可。

## 範例：啟用「<ruby>擺動視窗<rp>(</rp><rt>wobbly window</rt><rp>)</rp></ruby>」桌面效果

接下來我們來看怎麼用 Ansible 劇本啟用 KWin 的「擺動視窗」桌面效果。

這個桌面效果的功能就是讓你在左右拖曳視窗時，視窗會呈現像果凍般的擺動效果，增加桌面操作的趣味性。

我們一樣透過 `community.general.kdeconfig` 模組來修改 KWin 的設定檔，啟用這個桌面效果。只需要指定 `~/.config/kwinrc` 作為設定檔路徑，並在 `Plugins` 群組下將 `wobblywindowsEnabled` 設定為 `true` 即可。

## 範例：預設啟用 Kate 編輯器的「檔案系統瀏覽器」可接入元件

接下來我們來看看如何透過 Ansible 劇本預設啟用 Kate 編輯器的「檔案系統瀏覽器」可接入元件。這個是讓 Kate 編輯器的側邊欄可以瀏覽開啟的文件所在的目錄跟檔案的功能。

這個設定的所在位置位於家目錄底下的 `.local/share/kate/anonymous.katesession` 檔案，首先我們先透過 `ansible.builtin.file` 這個 Ansible 模組確保 `.local/share/kate` 這個資料夾存在，才能夠使用 `community.general.kdeconfig` 模組來建立或修改 Kate 的設定檔。

要注意 `ansible.builtin.file` 模組的 `mode` 參數值因為 YAML 直譯器數值型態認定的原因只建議使用字串作為值，也就是說 `0755` 必須要用引號括住讓它被判別為字串而非十進制或八進制的整數，不然有可能會被解讀為預期外之數值。

## 範例：客製 Dolphin 的工具列項目(1)

接下來我們來看怎麼用 Ansible 客製 Dolphin 工具列上要顯示的項目。這個設定的位置是在家目錄下的 .local/share/kxmlgui5/dolphin/dolphinui.rc 檔案，比較麻煩的是這個檔案只會在 Dolphin 軟體自定義工作列項目之後才會被建立，單純啟動 Dolphin 軟體是不會的，所以我們缺少可以拿來客製檔案內容的基底檔案。

這個檔案是 XML 標記語言的格式，要使用 `community.general.xml` 模組操作 XML 標記語言檔案的內容，我們需要在 Ansible 受管節點上安裝 lxml Python 軟體包。要做到這件事情我們可以使用 `ansible.builtin.package` 模組，因為安裝軟體到系統中需要系統管理權限，所以我們任務要加上 `become: true` 鍵讓模組使用 root 身分執行才能夠順利安裝。

`ansible.builtin.package`  模組跟 `ansible.builtin.apt` 與 `ansible.builtin.dnf` 模組不同的地方是它會自動偵測受管節點所使用的軟體包管理系統，並使用相應的模組來安裝軟體包，這樣我們就不需要針對不同的作業系統寫不同的安裝任務了。

## 範例：客製 Dolphin 的工具列項目(2)

接下來我們要根據 `~/.local/share/kxmlgui5/dolphin/dolphinui.rc` 檔案的存在與否決定要怎麼要進行後續的客製化操作，我們可以用 `ansible.builtin.stat` 這個模組來做到這件事，這個模組偵測指定檔案系統路徑的狀態，然後會透過回傳值中的 `stat` 字典將指定路徑檔案的檢查結果傳回，我們可以透過 `register` 任務參數將檢查結果的保存到一個變數中供接下來的任務進行分析。

下一個任務用到了 `when` 任務屬性來決定是否需要執行，這個屬性的值是一個 Jinja 模板引擎的表達式，表達式被解讀為 `true` 的話任務就會被執行。Jinja 表達式的語法不在這次演說的範疇中所以我們不會詳細說明，不過單純從語意來看您應該可以看得出這個任務會在 `~/.local/share/kxmlgui5/dolphin/dolphinui.rc` 檔案不存在的時候執行。這個任務使用 `ansible.builtin.file` 模組將 `~/.local/share/kxmlgui5/dolphin` 這個資料夾建立起來，這樣我們才能夠在接下來的任務中將 `dolphinui.rc` 這個檔案放進去。

## 範例：客製 Dolphin 的工具列項目(3)

下一個任務也是使用 `when` 任務屬性只在 `~/.local/share/kxmlgui5/dolphin/dolphinui.rc` 檔案不存在的時候才執行，這裡我們用 `ansible.builtin.copy` 這個模組將控制節點本地 Ansible 劇本所在目錄中 `files` 目錄底下從舊版 Dolphin 軟體獲得的 `kxmlgui5/dolphin/dolphinui.rc` 檔案上傳到受管節點的 `~/.local/share/kxmlgui5/dolphin/dolphinui.rc` 路徑，並指定其 Unix 檔案存取權限為 `0644`。

## 範例：客製 Dolphin 的工具列項目(4)

接下來在這個（檢查「回到上一層目錄」工具列選項是否已經存在）這個任務中，我們使用 `community.general.xml` 模組來解析 `~/.local/share/kxmlgui5/dolphin/dolphinui.rc` XML 檔案，並用下面這個 XPath 表達式來計算「在 `gui` 元素底下 `name` 屬性值為 `mainToolBar` 的 `ToolBar` 元素底下 `name` 屬性值為 `go_up` 的 `Action` 元素」元素數量，存進這個變數中，然後在接下來的這個（新增「回到上一層目錄」工具列選項到 Dolphin 檔案管理員的主工具列）這個任務中，如果前面數出來的數量為 `0`，就會「在 `gui` 元素底下 `name` 屬性值為 `mainToolBar` 的 `ToolBar` 元素底下 `name` 屬性值為 `go_back`的 `Action` 元素（也就是對應到這個 Dolphin 視窗中的「回上一頁」按鈕）」的後面（指：`insertafter` 參數）新增 `name` 屬性值為 `go_up` 的 `Action` 元素。

## Live demo?

這邊我們有一個剛裝好 KDE 桌面環境的 Ubuntu 虛擬機，你可以看到目前這些設定都還是預設值，我們現在來演示一下這些客製化劇本的實際操作過程。

在 [playbooks 資料夾](playbooks/)底下有一個[叫做 `apply-all-customizations.yml` 的 Ansible 自動化劇本](playbooks/apply-all-customizations.yml)，這個劇本會引入並執行我們剛剛所有提到的客製劇本，我們可以透過 `ansible-playbook playbooks/apply-all-customizations.yml` 這個命令來執行它。

在劇本執行過程中你會看到已經有部分的客製化設定被套用了，但是有些設定需要重新啟動軟體或是重新登入 KDE 桌面環境才能生效。

在重新登入 KDE 桌面環境之後，你應該要會看到所有的客製化設定都已經生效，像是 Dolphin 工具列上的「回到上一層目錄」按鈕已經出現，拖曳視窗會有「擺動視窗」的動畫效果，右上角的視窗裝飾已經變成像是 Windows 的風格，以及 Kate 編輯器側邊欄現在有「檔案系統瀏覽器」的選項。

## 結語

我這次的分享就到這邊，謝謝大家。
