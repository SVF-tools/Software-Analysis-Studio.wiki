## [SVFUtil](https://github.com/SVF-tools/SVF/tree/master/include/Util)
|Members|Meanings|
|------|------------------------------------------|
|[SVF::SVFUtil::outs](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfsvfutilouts)|output stream that can only output to a stream|
|[SVF::SVFUtil::isa](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfsvfutilisa) |instance of SVF object's "checking" operation |
|[SVF::SVFUtil::cast](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfutilcast)| SVF object's "checked cast" operation |
|[SVF::SVFUtil::dyn_cast](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfutildyn_cast)| SVF object's checking cast" operation |
|[SVF::SVFUtil::getSourceLoc](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#stdstring-svfutilgetsourcelocconst-value-val)|get source code line number & file name|
|[SVF::SVFUtil::getCallSite](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#const-instruction-svfutilgetcallsite) |return callsite ID |
|[SVF::SVFUtil::isIRFile](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#bool-svfsvfutilisirfileconst-stdstring-filename) |check the file is a LLVM IR file|

----
#### SVF::SVFUtil::outs()
- Output the SVF object while using object's "toString()" method 

    For example,

    An `ICFGNode *inode` can be operated by `SVFUtil::outs() << inode << "\n"` to output the `inode` nodeID, its subclass name and instruction value
    ```
    ICFGNode *inode;  // subclass object CallBlockNode : %call = call i32 (...) @source(),
    SVFUtil::outs() << inode << "\n"
   ```
   Debug-console results:
   ```
   IntraBlockNode 21 : %call = call i32 (...) @source()
   ```

----- 

#### SVF::SVFUtil::isa<>()
- The isa<> operator works exactly like the Java “instanceof” operator. It returns true or false depending on whether a reference or pointer points to an instance of the specified class. This can be very useful for constraint checking of various sorts

    For example,
    
    `ICFGNode* inode` subclass object is `CallBlockNode` so that we can use `SVFUtil:isa<CallBlockNode>(inode)` to check inode is the `CallBlockNode`. And it will return true if the (inode)parameter to the template is an instance of the template type argument(`CallBlockNode`).  Used like this:
    ```
    if (llvm::isa<Type>(myVal)) { ... }
    ```
-----

#### SVFUtil::cast<>()
- SVF object's "checked cast" operation. Return the argument parameter cast to the specified type.  This casting operator asserts that the type is correct, so it does not return null on failure. It does not allow a null argument (use cast_or_null for that).
    
    For example,

    ```
    cast<Instruction>(myVal)->getParent()
    ```
    Note that you should not use an isa<> test followed by a cast<>, for that use the dyn_cast<> operator.

-----

#### SVFUtil::dyn_cast<>()
- The dyn_cast<> operator is a "checking cast" operation. It checks to see if the operand is of the specified type, and if so, returns a pointer to it (this operator does not work with references). If the operand is not of the correct type, a null pointer is returned. Thus, this works very much like the dynamic_cast<> operator in C++, and should be used in the same circumstances. Typically, the dyn_cast<> operator is used in an if statement or some other flow control statement.

    For example, 

    ```
    if (RetCFGEdge* retEdge = dyn_cast<ICFGEdge>(Val)) {
    // ...
    }
    ```
    This form of the if statement effectively combines together a call to isa<> and a call to cast<> into one statement, which is very convenient.

-----

#### std::string SVFUtil::getSourceLoc(const Value* val)
- get source code line number & file name
    
    For example, 
    
    Instruction v is `%call = call i32 (...) @sink()` in line 6, and you can use `SVFUtil::getSourceLoc(v)` to navigate the instruction v's location in the source code
    
----

#### const Instruction* SVFUtil::getCallSite()
- return callsite ID
   
    For example, 
    
    `CallBlockNode` v is `%call = call i32 (...) @sink()`, you can use `SVFUtil::getCallSite() ` to fetch its following callsite.


-----

#### bool SVF::SVFUtil::isIRFile(const std::string &filename)
- check the file is a LLVM IR file

