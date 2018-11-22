## Configuration properties
### "algo"

| Algo | Info 
| --- | --- |
| **cryptonight** | **2MB** Scratchpad, used by Monero, Stellite, GRAFT, Masari and others
| **cryptonight-lite** | **1MB** Scratchpad, used by AEON, TURTLE and others
| **cryptonight-heavy** | **4MB** Scratchpad, used by LOKI, RYO, HAVEN, TUBE and others

### "pow-variant"

| Pow-Variant | Info 
| --- | --- |
| **auto** | Autodetect PoW V0 and V1 based on block version (-1 works aswell)
| **0** | Original PoW (V0)
| **1** | PoW (V1) a.k.a moneroV7 a.k.a aeonv7, nicehash(cryptonightv7)
| **2** | PoW (V2) a.k.a moneroV8, nicehash(cryptonightv8)
| **ipbc** | Use for BitTube (TUBE) a.k.a Interplanetary Broadcast Coin (IPBC)
| **xtl** | Use for Stellite (XTL) V4+
| **alloy** | Use for Alloy (XAO)
| **msr** | Use for Masari (MSR) a.k.a cryptonight-fast
| **xhv** | Use for Haven Protocol (XHV)
| **rto** | Use for Arto (RTO)
| **xfh** | Use for Freehaven Protocol (XFH/SWAP)

## Coin configurations

### Monero (XMR)

**Will fork on block 1685555 (2018-10-18) to v2. Make sure you update before to XMRigCC 1.8.+**

**Via Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "auto",
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=auto```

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

### Freehaven Protocol (XFH)

**Via Miner configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "xfh",
    ...
}
```
**or**

```--algo=cryptonight --pow-variant=xfh```

** NOT WORKING YET UNSUPPORTED **

**Via Proxy (XMRig 2.8.+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "xfh",
        ...
    }
}
```


### Turtlecoin (TRTL), UltraNote (XUN), Bitsum (BSM)

Forked to v1.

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

**Forked on block height 110000, make sure to update to XMRigCC 1.6.5+. And use "algo" : "cryptonight-heavy"**

**Via Miner configuration:**

```
{
    ...
    "algo" : "cryptonight-heavy", // Make sure you have XMRigCC v1.6.5+
    "pow-variant" : "tube", // "ipbc" should work aswell
    ...
}
```
**or** 

```--algo=cryptonight-heavy --pow-variant=ipbc```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
It's currently not supported by xmrig-proxy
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

### Superior, Leviar, Fonero (FNO) ...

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

Forked to cryptonight-fast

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

### Electroneum (ETN), Sumokoin (SUMO), Bitcoal (COAL), Dero, DinastyCoin (DCY), Karbo (KRB), ... 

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