The test suite is located inside the `tests/` folder.  
There are five test categories in the AZSLc test suite:  
1. Syntax tests
2. Semantic tests
3. Emission tests
4. Samples tests
5. Advanced tests

# Syntax Tests
In a syntax test, AZSLc is executed with the `--syntax` command line argument on all `.azsl` files located inside the `tests/Syntax/` folder.  
Simply create a `.azsl` file in the `tests/Syntax/` and it will be automatically picked up by the test suite and validated by the return code, which should be 0 for a successful result.  
Alternatively, when expecting syntax errors, the `.azsl` file should be created inside the `tests/Syntax/AsErrors/` folder. In this case the test suite expects an error code different than 0 for it to pass.  
  
# Semantic Tests
In a semantic test, AZSLc is executed with the `--semantic` command line argument on all `.azsl` files located inside the `tests/Semantic/` folder.  
Simply create a `.azsl` file in the `tests/Semantic/` and it will be automatically picked up by the test suite and validated by the return code, which should be 0 for a successful result.  
Alternatively, when expecting syntax errors, the `.azsl` file should be created inside the `tests/Semantic/AsErrors/` folder. In this case the test suite expects a **specific** error code that must be different than 0 for it to pass. The **specific** error code is defined by adding a comment in the `.azsl` file with the following pattern: `#EC <code>`, where `<code>` is just an integer. Example, from the file `tests/Semantic/AsErrors/typealias-selfrefer.azsl`:  
```
typealias X = X;  // #EC 36
```
In the example, above, it is expected that AZSLc fails semantic validation with error code **36**.  
  
# Emission tests
