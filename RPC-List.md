- If you need all available RPCs, check [this list](https://github.com/Brunoo16/samp-packet-list/wiki/RPC-List).  
- If you need 0.3.DL specific RPCs, check [this list](https://github.com/Brunoo16/samp-packet-list/wiki/0.3.DL-Specific-RPCs).

All the types of variables which are given there can be translated as:
- `INT8`, `INT16` and `INT32` => `PR_INT8`, `PR_INT16` and `PR_INT32`
- `UINT8`, `UINT16` and `UINT32` => `PR_UINT8`, `PR_UINT16` and `PR_UINT32`
- `float`, `bool` => `PR_FLOAT`, `PR_BOOL`
- `char[]` => `PR_STRING`

Compressed types:
- `CINT8`, `CINT16` and `CINT32` => `PR_CINT8`, `PR_CINT16` and `PR_CINT32`
- `CUINT8`, `CUINT16` and `CUINT32` => `PR_CUINT8`, `PR_CUINT16` and `PR_CUINT32`
- `CFLOAT`, `CBOOL` => `PR_CFLOAT`, `PR_CBOOL`
- `CSTRING` => `PR_CSTRING`