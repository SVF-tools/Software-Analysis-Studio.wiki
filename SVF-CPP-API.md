## [SVFUtil](https://github.com/SVF-tools/SVF/tree/master/include/Util)
|Members|Meanings|
|------|------------------------------------------|
|[SVF::SVFUtil::outs](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfsvfutilouts)|output stream similar to std::outs|
|[SVF::SVFUtil::isa](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfsvfutilisa) |instance of a class |
|[SVF::SVFUtil::cast](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfutilcast)| casting from a parent class to a child class |
|[SVF::SVFUtil::dyn_cast](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#svfutildyn_cast)| dynamic casting from a parent class to a child class, return null if not successful |
|[SVF::SVFUtil::getSourceLoc](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#stdstring-svfutilgetsourcelocconst-value-val)| give an LLVM value and return the source code line number & file name of a C/CPP file|
|[SVF::CallBlockNode::isCallSite](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF-CPP-API#inline-const-instruction-callblocknodegetcallsite-const) |return true if an LLVM instruction is a call instruction |
|[SVF::SVFUtil::isIRFile](https://github.com/SVF-tools/SVF-Teaching/wiki/SVF::Util#bool-svfsvfutilisirfileconst-stdstring-filename) |return true if the file is a LLVM IR file|

## [ICFGNode](https://github.com/SVF-tools/SVF/blob/master/include/Graphs/ICFGNode.h)

|Members|Meanings|
|------|------------------------------------------|
|[ICFGNode::toString](https://github.com/SVF-tools/SVF/blob/45460c79a7e8843f54bc0432e0f5bd6e5758e00e/include/Graphs/ICFGNode.h#L127)|return the content of this ICFGNode in the form of a string consisting of the nodeID, llvm instructions ...|
|[SVF::ICFGNode::getPAGEdges](https://github.com/SVF-tools/SVF/blob/45460c79a7e8843f54bc0432e0f5bd6e5758e00e/include/Graphs/ICFGNode.h#L121)|return the  PAGEdges residing in this ICFGNode|
|[SVF::CallBlockNode::getCallSite](https://github.com/SVF-tools/SVF/blob/45460c79a7e8843f54bc0432e0f5bd6e5758e00e/include/Graphs/ICFGNode.h#L381) | return the LLVM callsite | 
|[SVF::RetBlockNode::getCallSite](https://github.com/SVF-tools/SVF/blob/45460c79a7e8843f54bc0432e0f5bd6e5758e00e/include/Graphs/ICFGNode.h#L475)| return the LLVM callsite |
|[SVF::CallBlockNode::getRetBlockNode](https://github.com/SVF-tools/SVF/blob/45460c79a7e8843f54bc0432e0f5bd6e5758e00e/include/Graphs/ICFGNode.h#L387)| Given a CallBlockNode, return its corresponding RetBlockNode |
|[SVF::RetBlockNode::getActualRet](https://github.com/SVF-tools/SVF/blob/45460c79a7e8843f54bc0432e0f5bd6e5758e00e/include/Graphs/ICFGNode.h#L485)| Get the PAGNode (return variable variable) of this RetBlockNode |
|[SVF::CallBlockNode::getActualParms](https://github.com/SVF-tools/SVF/blob/45460c79a7e8843f54bc0432e0f5bd6e5758e00e/include/Graphs/ICFGNode.h#L418)| Get all the actual parameters of this CallBlockNode |


## [ICFGEdge](https://github.com/SVF-tools/SVF/blob/master/include/Graphs/ICFGEdge.h)
|Members|Meanings|
|------|------------------------------------------|
|SVF::ICFGEdge::isIntraCFGEdge| return true if it is an intra-procedural edge|
|SVF::ICFGEdge::isCallCFGEdge| return true if it is a call edge|
|SVF::ICFGEdge::isRetCFGEdge | return true if it is a return edge|
|SVF::CallCFGEdge::getCallSite| return its corresponding llvm call instruction|
|SVF::RetCFGEdge::getCallSite| return its corresponding llvm call instruction|


## [Worklist operations]()
|Members|Meanings|
|------|------------------------------------------|
|SVF::AndersenBase::isWorklistEmpty()| return true if the worklist is empty|
|SVF::AndersenBase::popFromWorklist()| return a node identifier from the worklist and remove it from the worklist|
|SVF::AndersenBase::pushIntoWorklist(NodeID id) | push/add a node into worklist|


## [Points-to set operations]() 
The following operations can be used for every pointer analysis implementation (e.g., AndersenPTA)

A [points-to set](https://github.com/SVF-tools/SVF/blob/master/include/Util/SVFBasicTypes.h#L88), denoted as `pts(ptr)`, in SVF is a mapping from pointer `ptr` to a set containing objects that `ptr` points to. Note that both the `ptr` and the objects are referred to as identifiers (`NodeID` type)

|Members|Meanings|
|------|------------------------------------------|
|SVF::BVDataPTAImpl::addPts(NodeID ptr, NodeID obj)| add `obj` into the points-to set of `ptr`; return true if the points-to set of `ptr` is changed|
|SVF::BVDataPTAImpl::unionPts(NodeID ptr1, NodeID ptr2)| union the points-to set of `ptr2` into that of `ptr1`; return true if the points-to set of `ptr1` is changed after the union|
|SVF::BVDataPTAImpl::getPts(NodeID ptr) | return the points-to set of `ptr`|

## [Alias Relations]() 
Two pointers (PAGNodes) are aliases if their points-to sets share common object(s) determined by points-to analysis (e.g., AndersenPTA)
|Members|Meanings|
|------|------------------------------------------|
|SVF::BVDataPTAImpl::alias(NodeID ptr1, NodeID ptr2)| Return true if the two pointers `ptr1` and `ptr2` are aliases|


## [ConstraintGraph](https://github.com/SVF-tools/SVF/blob/master/include/Graphs/ConsG.h), [ConstraintNode](https://github.com/SVF-tools/SVF/blob/master/include/Graphs/ConsGNode.h) and [ConstraintEdge](https://github.com/SVF-tools/SVF/blob/master/include/Graphs/ConsGEdge.h)
|Members|Meanings|
|------|------------------------------------------|
|SVF::ConstraintGraph::getConstraintNode(Node Id)| return the ConstraintNode* based on its identifier|
|SVF::ConstraintGraph::hasEdge(ConstraintNode* src, ConstraintNode* dst, ConstraintEdge::ConstraintEdgeK kind)| return true if the edge exists on the constraint graph, e.g., `hasEdge(src,dst,ConstraintEdge::Copy)`|
|SVF::ConstraintNode::getAddrInEdges()| return all the incoming address constraint edges (AddrCGEdge) of this node|
|SVF::ConstraintNode::getAddrOutEdges()| return all the outgoing address constraint edges (AddrCGEdge) of this node|
|SVF::ConstraintNode::getStoreInEdges()| return all the incoming store constraint edges (StoreCGEdge) of this node|
|SVF::ConstraintNode::getStoreOutEdges()| return all the outgoing store constraint edges (StoreCGEdge) of this node|
|SVF::ConstraintNode::getLoadInEdges()| return all the incoming load constraint edges (LoadCGEdge) of this node|
|SVF::ConstraintNode::getLoadOutEdges()| return all the outgoing load constraint edges (LoadCGEdge) of this node|
|SVF::ConstraintNode::getDirectInEdges() | return all the incoming copy/gep constraint edges (CopyCGEdge/GepCGEdge) of this node|
|SVF::ConstraintNode::getDirectOutEdges()| return all the outgoing copy/gep constraint edges (CopyCGEdge/GepCGEdge) of this node|
|SVF::ConstraintEdge::getSrcID()| return all the source node id of this edge|
|SVF::ConstraintEdge::getDstID()| return all the target node id of this edge|
|SVF::ConstraintEdge::getSrcNode()| return all the source node of this edge|
|SVF::ConstraintEdge::getDstNode()| return all the target node of this edge|
|SVF::AndersenPTA::addCopyEdge(NodeID src, NodeID dst)| add a copy constraint edge (CopyCGEdge) from a source to a target node; return true if added successfully|
|SVF::ConstraintGraph::addCopyCGEdge(NodeID src, NodeID dst)| add a copy constraint edge (CopyCGEdge) from a source to a target node; return true if added successfully|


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
- The `isa<>` operator works similar to Java's “instanceof” operator. It returns true or false depending on whether a reference or pointer points to an instance of the specified class. 

    For example,
    
    `ICFGNode* inode` subclass object is `CallBlockNode` so that we can use the following to check whether inode is of type`CallBlockNode`:
    ```
    if (SVFUtil::isa<CallBlockNode>(inode)) { ... }
    ```
-----

#### SVFUtil::cast<>()
- Casting a pointer or reference to an instance of a specified class. This casting fails and abort the program if the object or reference is not the specified class at runtime.
    
    For example,

    ```
    SVFUtil::cast<CallBlockNode>(inode)->getParent()
    ```
-----

#### SVFUtil::dyn_cast<>()
- The `dyn_cast<>` operator is a "checking cast" operation. It checks to see if the operand is of the specified type, and if so, returns a pointer to it (this operator does not work with references). If the operand is not of the correct type, a null pointer is returned. Thus, this works very much like the dynamic_cast<> operator in C++, and should be used in the same circumstances. 

    For example, 

    ```
    if (CallBlockNode* callNode = SVFUtil::dyn_cast<CallBlockNode>(inode)) {
    // ...
    }
    ```
    This form of `dyn_cast<>` is an effective combination of `isa<>` and `cast<>` as below:
    ```
    if (SVFUtil::isa<CallBlockNode>(inode)) { 
         CallBlockNode* callNode =  SVFUtil::cast<CallBlockNode>(inode);
    }
    ```
-----

#### std::string SVFUtil::getSourceLoc(const Value* val)
- return line number & file name of the original C/CPP source code
    
    For example, 
    
    Assuming an Instruction `val` is `%call = call i32 (...) @sink()` in line 6, and you can use `SVFUtil::getSourceLoc(val)` to navigate the instruction v's location in the source code
    
----

#### bool SVF::SVFUtil::isIRFile(const std::string &filename)
- return true if a file is a LLVM IR file

-----

#### inline const PAGEdgeList& getPAGEdges() const
- return this ICFGNode corresponding PAGEdgeList, 

     `typedef std::list<const PAGEdge*> PAGEdgeList;`
    
     For example, 

     Assuming that an `ICFGNode*` `v` `%0 = load i32, i32* %a, align 4` for collecting all it PAGEdges,  `PAGEdgeList paglist = v.getPAGEdges()`

------

#### ICFGNode::toString()
- return the content of this ICFGNode in the form of a string consisting of the nodeID, llvm instructions and its containing function

     Output Sample: 
           `NodeID: 15\nIntraBlockNode ID: 15   store i32 1, i32* %a, align 4 \{fun: main\}}`

-----

#### inline const Instruction* CallBlockNode::getCallSite() const
- return the LLVM call instruction 

    For example, 
    
    Assuming that `CallBlockNode*` `v` is `%call = call i32 (...) @sink()`, you can use `v->getCallSite() ` to fetch its LLVM call instruction.

#### inline const Instruction* RetBlockNode::getCallSite() const
- return the LLVM call instruction, similar as that of `CallBlockNode`.

-----

#### inline const Instruction* RetCFGEdge::getCallSite
- return its corresponding llvm call instruction 


