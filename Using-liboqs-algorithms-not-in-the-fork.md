If an algorithm is provided by liboqs but has not been listed as being supported by OQS-OpenSSL, it can still be used through either one of the two following methods:

- [oqsdefault](#oqsdefault)
- [Code Generation](#code-generation)

## oqsdefault

liboqs can be configured at compile-time to use any of its algorithms as the "default" algorithm.  If BoringSSL is told to use `oqs_kem_default` or `oqs_sig_default`, then it will respectively use whichever KEM or signature algorithm was set as the default in liboqs at compile time. To set the default algorithm:

1. Follow the instructions to set [OQS_KEM_DEFAULT](https://github.com/open-quantum-safe/liboqs/wiki/Customizing-liboqs#OQS_KEM_DEFAULT) and [OQS_SIG_DEFAULT](https://github.com/open-quantum-safe/liboqs/wiki/Customizing-liboqs#OQS_SIG_DEFAULT) in liboqs and proceed to build the project.

2. Recompile BoringSSL against the newly built liboqs as described in the [Quickstart section](https://github.com/open-quantum-safe/boringssl#quickstart)

## Code Generation

We also provide a code-generation mechanism to add new liboqs algorithms directly to the code base. To add a key-exchange or digital signature algorithm (the steps below assume the project root directory to be the starting point):

1. Add the algorithm metadata to `oqs-template/generate.yml` (following the conventions established therein)
2. Run `python3 oqs-template/generate.py`
3. Navigate to `crypto/obj` and run `go run objects.go` to re-generate the object-related files (`obj_dat.h`, `obj_mac.num`, `obj_mac.h`)