Note: this is a prototype, so the entire API is in flux

    class CPUsim
        var state                                           Contains the current registers, stored as 2-dimension dictionary IE: state["registers"][0] = register 0
        var lastState                                       Contains the state of the registers from the last cycle. Structure is same as 'state'
        var config                                          Contains meta information on every register (bitlength, aliases, notes, show?). stored as 3-dimension dictionary IE: config["r"][0]["bitlength"] = bitlength of register r0
        var stats                      #not implimented
        var engine                     #partially implimented

        <=  Setting Up =======================================================>
        def configSetDisplay                                Allows loading a different display interface (default loads 'class DisplaySimpleAndClean')
        def configSetInstructionSet                         Allows loading a different instruction set (default loads 'class InstructionSetDefault')
        def configSetParser                                 Allows loading a different parser (default loads 'class ParseDefault')
        def configSetPostCycleFunction                      Allows changing the function that executes after every cycle (default loads 'def _postCycleUserDefault')
        def configAddRegister                               Adds x amount of registers with 'key' name
        def configAddFlag                                   Adds a flag register with 'index' name
        def configConfigRegister                            Adds or modifies a specific register (key/index pair), and it's properties
        def inject                                          Writes a number directly to a register
        def extract                                         Get a number directly from a register
        def _postCycleUserDefault                           The function that executes after every cycle (loaded by default), copies new state to old state, resets 'flag' registers, etc]

        <=  Running Code =====================================================>
        def linkAndLoad                                     Takes in source code, 'compiles' it, loads it into memory
        def run                                             Runs code (use after 'def linkAndLoad')
        def lazy                        #not implimented    Takes in source code, 'compiles' it, runs it (without loading it into main memory)                         

        class compileDefault
            def compile

        <=  Available Displays ===============================================>
        class DisplaySimpleAndClean                         The default display, simple and clean for showing execution statuses and register values
            def runtime                                     Runs after every cycle, displays status of registers
            def postrun                                     Runs after execution has halted
        class DisplaySilent                                 Basically displays nothing
            def runtime
            def postrun

        <=  Parser Stuff =====================================================>
        class ParseDefault                                  Contains the tools to build a customized (and partially flawed) assembly parser. Turns assembly source code into a parse tree.
            class Node                                      A parse tree Node
                var type
                var token
                var child
                var parent
                var nodePrevious
                var nodeNext
                var lineNum
                var charNum
                def append
                def copyInfo
                def copyDeep
                def replace
                def remove
            def parseCode                                   Takes assembly source code, uses a series of rules to turn it into a parse tree. See 'class RiscVParser' for customization example.
            def _tokenize                                   The inital tokenizer
            def ruleCastInts                                The below are a collection of rules that manipulate the parse tree, indirectly 'parsing' the source code
            def ruleCastHex
            def ruleRemoveEmptyLines
            def ruleRemoveLeadingWhitespace
            def ruleStringSimple                            Known issue: due to the structure of the parser, there is no way to combine this rule and 'def ruleFilterLineComments' without 'z-fighting'. Would require new rule that handles string AND comments together.
            def ruleFilterLineComments                      Known issue: due to the structure of the parser, there is no way to combine this rule and 'def ruleStringSimple' without 'z-fighting'. Would require new rule that handles string AND comments together.
            def ruleContainer
            def ruleFindLabels
            def ruleLabelNamespace
            def ruleRemoveToken
            def ruleSplitLines
            def ruleSplitTokens
            def ruleNestContainersIntoInstructions
            def ruleLowerCase
            def ruleApplyAlias
            
        <=  Instruction Definition Stuff =====================================>
        class InstructionSetDefault                         A simplified instruction set implimentation
            var instructionSet
            var stats
            var directives
            def __init__                                    This is where the instruction set is 'mapped' to keywords and arguments. See 'class RiscVISA.__init__' for an advanced example
            def redirect                                    
            def enforceImm
            def opNop                                       The below are a number of base instructions that came be put together to make an instruction set
            def opAdd
            def opAND
            def opOR
            def opXOR
            def opJump
            def opShiftL
            def opShiftR
            def opHalt                      #Still figuring out syscalls

    <=  Example Partial Implimentation of RiscV ==============================> #Work in progress
    class RiscV                                             A more advanced example of creating a custom CPU
        var CPU                                             Contains an initialized instance of 'class CPUsim'
        def __init__                                        Sets up the CPU registers and memory and stuff
        def postCycle
        class RiscVISA
            var instructionSet
            var stats
            var directives
            def __init__                                    An advanced example of a customized instruction set
            def opSetLessThan                               A customized instruction
        class RiscVParser                                   A customized parser for loading RiscV like assembly code
            def parseCode                                   The customized parser
            def ruleContainerTokensFollowingInstruction     A customized rule