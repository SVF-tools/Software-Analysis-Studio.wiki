## [SVFUtil](https://github.com/SVF-tools/SVF/tree/master/include/Util)
|Members|Meanings|
|------|------------------------------------------|
|SVF::SVFUtil::outs|output stream that can only output to a stream|
|SVF::SVFUtil::isa| instance of SVF object's "checking" operation |
|SVF::SVFUtil::cast| SVF object's "checked cast" operation |
|SVF::SVFUtil::dyn_cast| SVF object's checking cast" operation |
|SVF::SVFUtil::getFunction| get the corresponding function based on its name|
|SVF::SVFUtil::getSourceLoc|get source code line number & file name|
|SVF::SVFUtil::isCallSite |check an instruction is a call or invoke type  |
|SVF::SVFUtil::isExtCall|check an instruction is a return type |
|SVF::SVFUtil::isIRFile |check the file is a LLVM IR file|
|SVF::SVFUtil::isReturn|check an instruction is a return type|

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
