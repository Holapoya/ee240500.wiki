# Topic
### Short range and low power wireless protocols
### AT commands
# Short range and low power wireless protocols
## Introduction
隨著微電子、電腦等技術的進步，促進了許多新型小型、可移動、功能強大的
計算設備的出現；但是人們還不滿足各設備獨立工作，進而希望它們能根據人的需要和追求而工作，因此就出現了在小範圍內能夠將所有的設備互連而組成的網路，例如ZigBee。
### ZigBee
ZigBee是新一代的無線通訊技術，能在小範圍內將許多設備互相連結，內涵架構可分為為實體層(PHY)、媒體存取層(MAC)、網路層(NWK)、應用層(APL)等，並且由IEEE 802.15.4標準規範主導實體層(PHY)、媒體存取控制層(MAC)，擁有低傳輸速率、短距離、低消耗功率、架構簡單、支援大量網路節點與多種網路拓撲等等優點。
## Related parts of our lab
這次的LAB會再Linux和Nitrogen6X board上試著使用XBee(類似ZigBee)，並利用它連接車子執行Propeller-Boe-Bot-Receiver.side，學會了可能對final project會有很大的幫助。
## Questions about the topic or our lab
目前沒有問題。

# AT commands
## Introduction
AT commands即Attention commands，即是操控藍芽模組指令的統稱，是從終端設備(Terminal Equipment，TE)或數據終端設備(Data Terminal Equipment，DTE)向Terminal Adapter(TA)或數據電路終端設備(Data Circuit Terminal Equipment，DCE)發送的commands，但其實AT命令並非透過藍芽無線傳輸，而是模組的TxD和RxD接腳；另外，AT命令的名稱和語法沒有統一的規範，即使模組採用相同的晶片，內部韌體版本不同，AT命令可能就不一樣。
## Related parts of our lab
在這次lab中會學習使用AT commands對XBee模組下指令，故學會使用AT commands對final project也很重要。
## Questions about the topic or our lab
目前沒有問題。
