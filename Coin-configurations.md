# OUTDATED!

## Configuration properties
### "algo"

| Algo | Info 
| --- | --- |
| **cryptonight** | **2MB** Scratchpad, used by Monero, Stellite, GRAFT, Masari and others
| **cryptonight-lite** | **1MB** Scratchpad, used by AEON, TURTLE and others
| **cryptonight-heavy** | **4MB** Scratchpad, used by LOKI, RYO, HAVEN, TUBE and others
| **cryptonight-ultralite** | **256KB** Scratchpad, used by Turtle, LOKI, DEGO and others

### "pow-variant"

| Pow-Variant | Info 
| --- | --- |
| **auto** | Autodetect PoW V0 and V1 based on block version (-1 works aswell)
| **0** | Original PoW (V0)
| **1** | PoW (V1) a.k.a moneroV7 a.k.a aeonv7, nicehash(cryptonightv7)
| **2** | PoW (V2) a.k.a moneroV8, nicehash(cryptonightv8)
| **r** | PoW (V4) a.k.a moneroV10, cn/r
| **wow** | PoW (V4) Use for Wownereo, (modiefied cn/r)
| **ipbc** | Use for BitTube (TUBE) a.k.a Interplanetary Broadcast Coin (IPBC)
| **xtl** | Use for Stellite (XTL) V4+
| **alloy** | Use for Alloy (XAO)
| **msr** | Use for Masari (MSR) a.k.a cryptonight-fast
| **xhv** | Use for Haven Protocol (XHV)
| **rto** | Use for Arto (RTO)
| **xfh** | Use for Freehaven Protocol (XFH) a.k.a cryptonight-heavy-superfast
| **upx** | Use for uPlexa (UPX)

**If your coin doesn't have an own variant the, variant is most propably "1" or "2"**


## Coin configurations

### Cryptonight (2MB Scratchpad) based coin:

**XMR, XTL, MSR, RTO, XFH, LETHEAN, GRAFT, ETN, SUMO, ...**

**XMRigCC (CPU version) Via Miner configuration:**


```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "auto", // put the right variant here, otherwise XMRigCC will try to autodect. Make sure you keep the ""
    ...
}
```

**XMRigCC-amd (GPU version) Via Miner configuration:**


```
{
    ...
    "algo" : "cryptonight",
    ...
    "pools": [
    {
        ...
        "variant" : "auto", // put the right variant here, otherwise XMRigCC-amd will try to autodect. Make sure you keep the ""
        ...
    }
}
```

**Alternative with XMRig-proxy**

```--algo=cryptonight --variant=auto```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn",
    ...
    "pools": [
    {
        ...
        "variant" : "auto",
        ...
    }
}
```

### Cryptonight-Lite (1MB Scratchpad) based coin:

**AEON, IRD, ARQ, XUN, BSM, BTCN, ...**

**XMRigCC (CPU version) Via Miner configuration:**


```
{
    ...
    "algo" : "cryptonight-lite",
    "pow-variant" : "auto", // put the right variant here, otherwise XMRigCC will try to autodect. Make sure you keep the ""
    ...
}
```

**XMRigCC-amd (GPU version) Via Miner configuration:**


```
{
    ...
    "algo" : "cryptonight-lite",
    ...
    "pools": [
    {
        ...
        "variant" : "auto", // put the right variant here, otherwise XMRigCC-amd will try to autodect. Make sure you keep the ""
        ...
    }
}
```

**Alternative with XMRig-proxy**

```--algo=cryptonight-lite --variant=auto```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn-lite",
    ...
    "pools": [
    {
        ...
        "variant" : "auto", // put the right variant here, otherwise XMRigCC-amd will try to autodect. Make sure you keep the ""
        ...
    }
}
```

### Cryptonight-Heavy (4MB Scratchpad) based coin:

**Haven, RYO, BLOC, TUBE, LOKI, NBR**

**XMRigCC (CPU version) Via Miner configuration:**


```
{
    ...
    "algo" : "cryptonight-heavy",
    "pow-variant" : "auto", // put the right variant here, otherwise XMRigCC will try to autodect. Make sure you keep the ""
    ...
}
```

**XMRigCC-amd (GPU version) Via Miner configuration:**


```
{
    ...
    "algo" : "cryptonight-heavy",
    ...
    "pools": [
    {
        ...
        "variant" : "auto", // put the right variant here, otherwise XMRigCC-amd will try to autodect. Make sure you keep the ""
        ...
    }
}
```

**Alternative with XMRig-proxy**

```--algo=cryptonight-heavy --variant=auto```

**Via Proxy (XMRig 2.6.2+) configuration:**

```
{
    ...
    "algo" : "cn-heavy",
    ...
    "pools": [
    {
        ...
        "variant" : "auto", // put the right variant here, otherwise XMRigCC-amd will try to autodect. Make sure you keep the ""
        ...
    }
}
```