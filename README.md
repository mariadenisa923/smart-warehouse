# 🤖 Smart Warehouse & Order Fulfillment System

Proiect universitar dezvoltat pentru cursul de **Algoritmi și Structuri de Date**. Această aplicație web interactive simulează un sistem inteligent de gestionare a unui depozit logistic, punând în practică structuri de date fundamentale și algoritmi avansați.

---

## 🛠️ Structuri de Date și Algoritmi Implementați

1. **Algoritmul lui Dijkstra (Grafuri / Matrice de Adiacență):**
   * **Rol:** Calculează cel mai scurt drum pe care un robot autonom trebuie să îl parcurgă în depozit pentru a colecta un produs, ocolind obstacolele și rafturile.
   * **Complexitate:** $O((V + E) \log V)$

2. **Coadă cu Priorități bazată pe Max-Heap:**
   * **Rol:** Procesarea eficientă a comenzilor clienților. Comenzile de tip VIP / Prioritare sunt deservite înaintea celor standard, indiferent de momentul sosirii.
   * **Complexitate:** $O(\log N)$ pentru inserare și extragere.

3. **Tabel de Dispersie (Hash Table cu Separate Chaining):**
   * **Rol:** Căutarea instantanee în stoc a produselor după codul SKU. Coliziunile sunt gestionate prin liste înlănțuite în interiorul fiecărui *bucket*.
   * **Complexitate:** $O(1)$ timp mediu de căutare.

4. **Arbore Binar de Căutare (BST):**
   * **Rol:** Menținerea unui catalog de produse sortat după preț, permițând căutarea rapidă și parcurgerea *In-Order* pentru afișarea prețurilor crescătoare.
   * **Complexitate:** $O(\log N)$ în caz mediu.

---

## 🚀 Cum se rulează aplicația

Proiectul este conceput pentru a fi ușor de testat și nu necesită instalarea unor medii complexe de dezvoltare sau servere backend.

1. **Clonează sau descarcă** acest repository pe calculatorul tău:
   ```bash
   git clone [https://github.com/USERNAME/smart-warehouse.git](https://github.com/USERNAME/smart-warehouse.git)