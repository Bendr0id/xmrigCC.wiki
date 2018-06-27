## Configuration properties
### "algo"

| Algo | Info 
| --- | --- |
| **cryptonight** | **2MB** Scratchpad, used by Monero, Stellite, GRAFT, Masari and others
| **cryptonight-lite** | **1MB** Scratchpad, used by AEON, TURTLE, TUBE and others
| **cryptonight-heavy** | **4MB** Scratchpad, used by LOKI, RYO, HAVEN and others

### "pow-variant"

| Pow-Variant | Info 
| --- | --- |
| **auto** | Autodetect PoW V0 and V1 based on block version (-1 works aswell)
| **0** | Original PoW (V0)
| **1** | PoW (V1) a.k.a moneroV7 a.k.a aeonv7, nicehash(cryptonightv7)
| **ipbc** | Use for BitTube (TUBE) a.k.a Interplanetary Broadcast Coin (IPBC)
| **xtl** | Use for Stellite (XTL) V4+
| **alloy** | Use for Alloy (XAO)
| **msr** | Use for Masari (MSR)
| **xhv** | Use for Haven Protocol (XHV)
| **rto** | Use for Arto (RTO)

## Coin configurations

### Monero (XMR)

Forked at block height 1546000 to v1.

**Via Miner configuration:**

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

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "1",
        ...
    }
}
```

### AEON

Forked at block height: 963500 to v1.

**Via Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-lite",
    "pow-variant" : "1", // -1 (Autodetect will work too)
    ...
}
```
**or**

```--algo=cryptonight-lite --pow-variant=1```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn-lite",
    ...
    "pools": [
    {
        ...
        "variant" : "1",
        ...
    }
}
```

### Loki (LOKI), Ryo (RYO)

Forked to cryptonight-heavy.

**Via Miner configuration:**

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

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn-heavy",
    ...
    "pools": [
    {
        ...
        "variant" : "-1",
        ...
    }
}
```

### Haven Protocol (XHV)

Forked to cryptonight-heavy XHV at block 89200.

**Via Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-heavy",
    "pow-variant" : "xhv",
    ...
}
```
**or**

```--algo=cryptonight-heavy --pow-variant=xhv```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn-heavy",
    ...
    "pools": [
    {
        ...
        "variant" : "xhv",
        ...
    }
}
```


### Turtlecoin (TRTL)

Forked at block height 350000 to v1.

**Via Miner configuration:**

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

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn-lite",
    ...
    "pools": [
    {
        ...
        "variant" : "1",
        ...
    }
}
```

### Stellite (XTL)

Forked at block height 100800 to v1.

**Stellite will fork soon to the "xtl" variant.**

**Via Miner configuration:**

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

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "1",
        ...
    }
}
```

### Arto (RTO)

**Via Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "rto",
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=rto```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "rto",
        ...
    }
}
```

### Graft (GRFT)

Forked at block height 65110 to v1.

**Via Miner configuration:**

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

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "-1",
        ...
    }
}
```

### BitTube (TUBE) a.k.a Interplanetary Broadcast Coin (IPBC)

**Will fork on block height 110000, make sure to update to XMRigCC 1.6.5+. And use "algo" : "cryptonight-heavy" after fork**

Forked at block height 54881.

**Via Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-lite", // before XMRigCC v1.6.3 use "cryptonight-lite-ipbc" instead
    "pow-variant" : "tube", // "ipbc" should work aswell
    ...
}
```
**or** 

```--algo=cryptonight-lite --pow-variant=ipbc```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn-lite",
    ...
    "pools": [
    {
        ...
        "variant" : "ipbc", // tube should work aswell
        ...
    }
}
```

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


**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "alloy",
        ...
    }
}
```

### Intense (ITNS), Fonero (FNO), Electroneum (ETN) ...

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

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "1",
        ...
    }
}
```

### Masari (MSR)

Forked to monerov7. Will fork to its own v7 soon.

**Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "msr", // if you this, it will autodetect the upcoming fork
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=msr```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "msr",
        ...
    }
}
```

### Sumokoin (SUMO), Bitcoal (COAL), Dero, UltraNote (XUN), DinastyCoin (DCY), Karbo (KRB), Leviar (XLC), ... 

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

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "0",
        ...
    }
}
```