## [SVFUtil](https://github.com/SVF-tools/SVF/tree/master/include/Util)
|Members|Meanings|
|------|------------------------------------------|
|[SVF::SVFUtil::outs](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfsvfutilouts)|output stream similar to std::outs|
|[SVF::SVFUtil::isa](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfsvfutilisa) |instance of a class |
|[SVF::SVFUtil::cast](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfutilcast)| casting from a parent class to a child class |
|[SVF::SVFUtil::dyn_cast](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfutildyn_cast)| dynamic casting from a parent class to a child class, return null if not successful |
|[SVF::SVFUtil::getSourceLoc](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#stdstring-svfutilgetsourcelocconst-value-val)| give an LLVM value and return the source code line number & file name of a C/CPP file|
|[SVF::SVFUtil::isCallSite](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#const-instruction-svfutilgetcallsite) |return true if an LLVM instruction is a call instruction |
|[SVF::SVFUtil::isIRFile](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#bool-svfsvfutilisirfileconst-stdstring-filename) |return true if the file is a LLVM IR file|

## [ICFGNode]()

|Members|Meanings|
|------|------------------------------------------|
|[ICFGNode::toString](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF-C-API#icfgnodetostring)|return the content of this ICFGNode in the form of a string consisting of the nodeID, llvm instructions ...|
|[SVF::ICFGNode::getPAGEdges](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF-C-API#inline-const-pagedgelist-getpagedges-const)|return the  PAGEdges residing in this ICFGNode|
|[SVF::CallBlockNode::getCallSite](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF-C-API#inline-const-instruction-callblocknodegetcallsite-const) | return the LLVM callsite | 
|[SVF::RetBlockNode::getCallSite](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF-C-API#inline-const-instruction-retblocknodegetcallsite-const)| return the LLVM callsite |


## [ICFGEdge]()
|Members|Meanings|
|------|------------------------------------------|
|SVF::ICFGEdge::isIntraCFGEdge| return true if it is an intra-procedural edge|
|SVF::ICFGEdge::isCallCFGEdge| return true if it is a call edge|
|SVF::ICFGEdge::isRetCFGEdge | return true if it is a return edge|
|SVF::CallCFGEdge::getCallSite| return its corresponding llvm call instruction|
|SVF::RetCFGEdge::getCallSite| return its corresponding llvm call instruction|


----
#### SVF::SVFUtil::outs()
- Output the content of a node on ICFG

    For example,

   ```
    ICFGNode *inode = ...;  // subclass object CallBlockNode : %call = call i32 (...) @source(),
    SVFUtil::outs() << *inode << "\n"
    SVFUtil::outs() << inode->toString() << "\n"
   ```
    The output is ``IntraBlockNode 21 : %call = call i32 (...) @source()`` using one of the following two:

----- 

#### SVF::SVFUtil::isa<>()
- The isa<> operator works similar to Java's “instanceof” operator. It returns true or false depending on whether a reference or pointer points to an instance of the specified class. 

    For example,
    
    `ICFGNode* inode` subclass object is `CallBlockNode` so that we can use the following to check whether inode is of type`CallBlockNode`:
    ```
    if (SVFUtil::isa<CallBlockNode>(inode)) { ... }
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
- check the file is a LLVM IR file and return bool value.

-----

#### inline const PAGEdgeList& getPAGEdges() const
- return this ICFGNode corresponding PAGEdgeList, 

     typedef std::list<const PAGEdge*> PAGEdgeList;
    
     For example, 

     ICFGNode v `%0 = load i32, i32* %a, align 4` for collecting all it PAGEdges,  `PAGEdgeList paglist = v.getPAGEdges()`

------

#### ICFGNode::toString
- print out ICFGNode corresponding details: NodeID , ICFGNode subclass type, llvm instruction and function location

     Output Sample: 
           `NodeID: 15\nIntraBlockNode ID: 15   store i32 1, i32* %a, align 4 \{fun: main\}}`


-----

#### inline const Instruction* CallBlockNode::getCallSite() const
- return LLVM callsite

    Instruction type is llvm instruction callsite number

    For example, 
    
    `CallBlockNode` v is `%call = call i32 (...) ` has two instructions call site. So that each of the call site has one unique following callsite ID number which the type is `llvm::Instruction` 

#### inline const Instruction* RetBlockNode::getCallSite() const
- return LLVM callsite

    Instruction type is llvm instruction callsite number

    Same with `CallBlockNode`, when the one basic block function finished, `RetBlockNode` closed this current block and connect to the FunExitBlockNode. The callsite will be exactly same with the beginning of the CallBlockNode's call site for corresponding with the same function label and standing out of others.

-----

#### bool SVF::ICFGEdge::isCallCFGEdge()
- whether it is a Call Edge and return with the bool value 
#### bool SVF::ICFGEdge::isIntraCFGEdge()
- whether it is an Intra Edge and return with the bool value 
#### bool SVF::ICFGEdge::isRetCFGEdge()
- whether it is a return Edge and return with the bool value 
#### inline const Instruction* CallCFGEdge::getCallSite
- return its corresponding CallBlockNode's call edge llvm instruction callsite

#### inline const Instruction* RetCFGEdge::getCallSite
- return its corresponding RetBlockNode's return edge llvm instruction callsite


