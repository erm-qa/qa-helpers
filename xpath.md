## Визуализация осей XPath в виде графов

- [Базовая иерархия документа](#базовая-иерархия-документа)
- [Ось `child::` (Дети)](#ось-child-дети)
- [Ось `parent::` (Родитель)](#ось-parent-родитель)
- [Ось `ancestor::` (Предки)](#ось-ancestor-предки)
- [Ось `descendant::` (Потомки)](#ось-descendant-потомки)
- [Ось `following-sibling::` (Следующие братья/сёстры)](#ось-following-sibling-следующие-братьясёстры)
- [Ось `preceding-sibling::` (Предыдущие братья/сёстры)](#ось-preceding-sibling-предыдущие-братьясёстры)
- [Ось `following::` (Все следующие узлы)](#ось-following-все-следующие-узлы)

---
### Базовая иерархия документа

Сначала посмотрим на дерево документа, от которого будем отталкиваться. Контекстный узел — `<book id="b1">`.

```mermaid
flowchart TD
    DOC["Document Root"] --> BStore[bookstore]

    subgraph ContextNode [Контекстный узел и его окружение]
        direction LR
        B1[book id='b1'] -.-|context| CTX((" "))
        B1 --> T1[title lang='en']
        T1 --> TXT1["#text: XPath Basics"]
        B1 --> A1[author]
        A1 --> TXT2["#text: John Doe"]
        B1 --> P1[price]
        P1 --> TXT3["#text: 29.99"]
    end

    subgraph Siblings [Братья и сёстры]
        direction LR
        B2[book id='b2']
    end

    BStore --> B1
    BStore --> B2

    B2 --> T2[title lang='fr']
    T2 --> TXT4["#text: Advanced XPath"]
    B2 --> A2[author]
    A2 --> TXT5["#text: Jane Smith"]

    style CTX fill:#ffcccc,stroke:#333,stroke-width:2px
    style B1 fill:#ccffcc,stroke:#333,stroke-width:2px
```

---

### Ось `child::` (Дети)

Прямое соединение вниз на один уровень.

```mermaid
flowchart
    CTX["book (Контекстный узел)"] --> T[title]
    CTX --> A[author]
    CTX --> P[price]

    style CTX fill:#ccffcc,stroke:#333,stroke-width:2px
    linkStyle 0,1,2 stroke:blue,stroke-width:2px
```

---

### Ось `parent::` (Родитель)

Прямое соединение вверх на один уровень.

```mermaid
flowchart
    BStore[bookstore] --> CTX["book (Контекстный узел)"]

    style CTX fill:#ccffcc,stroke:#333,stroke-width:2px
    linkStyle 0 stroke:red,stroke-width:2px
```

---

### Ось `ancestor::` (Предки)

Цепочка соединений вверх до корня.

```mermaid
flowchart
    DOC["Document Root"] --> BStore[bookstore] --> CTX["book (Контекстный узел)"]

    style CTX fill:#ccffcc,stroke:#333,stroke-width:2px
    linkStyle 0,1 stroke:green,stroke-width:2px
```

---

### Ось `descendant::` (Потомки)

Все узлы вниз по иерархии.

```mermaid
flowchart
    CTX["book (Контекстный узел)"] --> T[title]
    CTX --> A[author]
    CTX --> P[price]
    T --> T1["#text: XPath Basics"]
    A --> T2["#text: John Doe"]
    P --> T3["#text: 29.99"]

    style CTX fill:#ccffcc,stroke:#333,stroke-width:2px
    linkStyle 0,1,2,3,4,5 stroke:purple,stroke-width:2px
```

---

### Ось `following-sibling::` (Следующие братья/сёстры)

Узлы на том же уровне, следующие *после* контекстного.

```mermaid
flowchart LR
    BStore[bookstore]

    subgraph Siblings [Братья и сёстры]
        direction LR
        B1[book id='b1'] -.-|context| CTX((" "))
        B2[book id='b2']
    end

    BStore --> B1
    BStore --> B2

    B1 -.->|following-sibling| B2

    style CTX fill:#ffcccc,stroke:#333,stroke-width:2px
    style B1 fill:#ccffcc,stroke:#333,stroke-width:2px
    linkStyle 3 stroke:orange,stroke-width:2px,stroke-dasharray: 5 5
```

---

### Ось `preceding-sibling::` (Предыдущие братья/сёстры)

Узлы на том же уровне, следующие *до* контекстного. *Для первого элемента `<book>` эта ось пуста.*

```mermaid
flowchart LR
    BStore[bookstore]

    subgraph Siblings [Братья и сёстры]
        direction LR
        B0[book id='b0']
        B1[book id='b1'] -.-|context| CTX((" "))
    end

    BStore --> B0
    BStore --> B1

    B0 -.->|preceding-sibling| B1

    style CTX fill:#ffcccc,stroke:#333,stroke-width:2px
    style B1 fill:#ccffcc,stroke:#333,stroke-width:2px
    linkStyle 3 stroke:brown,stroke-width:2px,stroke-dasharray: 5 5
```

---

### Ось `following::` (Все следующие узлы)

Все узлы в документе, которые встречаются *после* контекстного.

```mermaid
flowchart TD
    BStore[bookstore]

    subgraph Context [Контекстная ветвь]
        B1[book id='b1'] -.-|context| CTX((" "))
        B1 --> T1[title]
        B1 --> A1[author]
        B1 --> P1[price]
    end

    subgraph Following [Последующие узлы]
        B2[book id='b2']
        B2 --> T2[title lang='fr']
        B2 --> A2[author]
        T2 --> TXT4["#text: Advanced XPath"]
        A2 --> TXT5["#text: Jane Smith"]
    end

    BStore --> B1
    BStore --> B2

    CTX -.->|following::| B2
    CTX -.->|following::| T2
    CTX -.->|following::| A2
    CTX -.->|following::| TXT4
    CTX -.->|following::| TXT5

    style CTX fill:#ffcccc,stroke:#333,stroke-width:2px
    style B1 fill:#ccffcc,stroke:#333,stroke-width:2px
    linkStyle 5,6,7,8,9 stroke:cyan,stroke-width:2px,stroke-dasharray: 5 5
```

Эти диаграммы показывают, как движется процессор XPath по графу документа при использовании каждой оси.
