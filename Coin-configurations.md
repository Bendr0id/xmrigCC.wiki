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
| **XLT** | Use for Stellite (XLT) V4+
| **ALLOY** | Use for Alloy (XAO)


## Coin configurations

### Monero (XMR)

Forked at block height 1546000

**Configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "1", // -1 (Autodetect will work too)
    ...
}
```
or 

```--algo=cryptonight --pow-variant=1```



### AEON

Not yet forked.

**Configuration:**

```
{
    ...
    "algo" : "cryptonight-lite",
    "pow-variant" : "0", // -1 (Autodetect will work too)
    ...
}
```
or 

```--algo=cryptonight-lite --pow-variant=0```



### Sumokoin (SUMO)

Forked at block height 116520.

**Configuration:**

```
{
    ...
    "algo" : "cryptonight-heavy",
    "pow-variant" : "-1", // Currently not used in cryptonight-heavy algo
    ...
}
```
or 

```--algo=cryptonight-heavy --pow-variant=-1```



### Turtlecoin (TRTL)

Forked at block height 350000.

**Configuration:**

```
{
    ...
    "algo" : "cryptonight-lite",
    "pow-variant" : "1",
    ...
}
```
or 

```--algo=cryptonight-lite --pow-variant=1```



### Stellite (XLT)

Forked at block height 100800. 

**After fork to V4 use "xtl" as pow-variant**

**Configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "1", // use xtl after V4 fork
    ...
}
```
or 

```--algo=cryptonight --pow-variant=1```



### Graft (GRFT)

Forked at block height 65110. 

**Configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "1", // -1 (Autodetect will work too)
    ...
}
```
or 

```--algo=cryptonight --pow-variant=1```



### Haven Protocol (XHV)

Forked. 

**Configuration:**

```
{
    ...
    "algo" : "cryptonight-heavy",
    "pow-variant" : "-1", // Currently not used in cryptonight-heavy algo
    ...
}
```
or 

```--algo=cryptonight-heavy --pow-variant=-1```



### Interplanetary Broadcast Coin (IPBC)

Forked at block height 54881.

**Configuration:**

```
{
    ...
    "algo" : "cryptonight-lite", // before XMRigCC 1.6.3 use "cryptonight-lite-ipbc" instead
    "pow-variant" : "ipbc", // before XMRigCC 1.6.3 this parameter can be removed
    ...
}
```
or 

```--algo=cryptonight-lite --pow-variant=ipbc```



### Masari (MSR)

Forked at block height 170000.

**Configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "1",
    ...
}
```
or 

```--algo=cryptonight --pow-variant=1```



### Alloy (XAO)

Forked.

**Configuration:**

```
{
    ...
    "algo" : "cryptonight",
    "pow-variant" : "alloy",
    ...
}
```
or 

```--algo=cryptonight --pow-variant=alloy```

