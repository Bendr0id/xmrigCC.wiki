## Configuration properties
### "algo"

| Algo | Info 
| --- | --- |
| **cryptonight** | **2MB** Scratchpad, used by Monero, Stellite, GRAFT, Masari and others
| **cryptonight-lite** | **1MB** Scratchpad, used by AEON, TURTLE, IPBC and others
| **cryptonight-heavy** | **4MB** Scratchpad, used by SUMO, HAVEN and others

### "pow-variant"

| Pow-Variant | Info 
| --- | --- |
| **-1** | Autodetect PoW V0 and V1 based on block version
| **0** | Original PoW (V0)
| **1** | PoW (V1) aka moneroV7
| **IPBC** | Use for Interplanetary Broadcast Coin (IPBC)
| **XTL** | Use for Stellite (XTL) V4+
| **ALLOY** | Use for Alloy (XAO)


## Coin configurations

### Monero (XMR)

Forked at block height 1546000 to v1.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "1", // -1 (Autodetect will work too)
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=1```



### AEON

Not yet forked, still v0.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-lite",
    "pow-variant" : "0", // -1 (Autodetect will work too)
    ...
}
```
**or**

```--algo=cryptonight-lite --pow-variant=0```



### Sumokoin (SUMO), Haven Protocol (XHV)

Forked to cryptonight-heavy.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-heavy",
    "pow-variant" : "-1", // Currently not used in cryptonight-heavy algo
    ...
}
```
**or**

```--algo=cryptonight-heavy --pow-variant=-1```



### Turtlecoin (TRTL)

Forked at block height 350000 to v1.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-lite",
    "pow-variant" : "1",
    ...
}
```
**or**

```--algo=cryptonight-lite --pow-variant=1```



### Stellite (XTL)

Forked at block height 100800 to v1.

**Stellite will fork soon to the "xtl" variant.**

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "1", // use xtl after V4 fork
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=1```



### Graft (GRFT)

Forked at block height 65110 to v1.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "-1", // 1 (Force to 1 will work too)
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=-1```



### Interplanetary Broadcast Coin (IPBC)

Forked at block height 54881.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-lite", // before XMRigCC 1.6.3 use "cryptonight-lite-ipbc" instead
    "pow-variant" : "ipbc", // before XMRigCC 1.6.3 this parameter can be removed
    ...
}
```
**or** 

```--algo=cryptonight-lite --pow-variant=ipbc```



### Alloy (XAO)

Forked.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "alloy",
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=alloy```



### Intense (ITNS), Fonero (FNO), Masari (MSR), ...

Forked to v1.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "1",
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=1```

### Bitcoal (COAL), Dero, Electroneum (ETN), UltraNote (XUN), DinastyCoin (DCY), Karbo (KRB), Leviar (XLC), ... 

Not forked yet, still v0.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "0",
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=0```