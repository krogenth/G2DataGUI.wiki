High Level Shader Language Compiled Bytecode

Found in ./, handles graphics drawing

Structure follows(this information was acquired from another github repo, but I have lost the link, will update when I find the information again):

	Chunk type {

		ICFE 	//	Interface. Describes any interfaces, and implementing classes, present in the source HLSL.
		ISGN 	//	Input signature
		OSG5 	//	Output signature (SM5)
		OSGN 	//	Output signature
		PCSG 	//	Patch constant signature
		RDEF 	//	Resource definition. Describes constant buffers and resource bindings.
		SDGB 	//	Shader debugging info (old-style)
		SFI0 	//	Not really sure… it stores a value that indicates whether double-precision floating point operations are enabled, but I don’t know why that needs to be in its own chunk
		SHDR 	//	Shader (SM4). The shader itself.
		SHEX 	//	Shader (SM5)
		SPDB 	//	Shader debugging info (new-style)
		STAT 	//	Statistics. Useful statistics about the shader, such as instruction count, declaration count, etc.

	}
	
	DXBL {

		16 byte Checksum	//	Proprietary, likely cannot determine
		04 byte ???			//	Always 1
		04 byte File byte size
		04 byte Chunk count
		04 byte RDEF chunk offset
		04 byte ISGN chunk offset
		04 byte OSGN chunk offset
		04 byte SHDR chunk offset
		04 byte STAT chunk offset

	}
	
	CHUNKS {
		
		RDEF
			04 byte Remaining chunk byte size
			04 byte Constant buffer count
				04 byte Offset to Constant
			04 byte Resource binding count
				04 byte Offset to Resource
			01 byte Minor Version
			01 byte Major Version
			02 byte Program type
			04 byte Bitflags
			04 byte Offset to "creator" string
		
		ISGN
			04 byte Remaining chunk byte size
		
		OSGN
			04 byte Remaining chunk byte size
		
		SHDR
			04 byte Remaining chunk byte size
		
		STAT
			04 byte Remaining chunk byte size
		
	}