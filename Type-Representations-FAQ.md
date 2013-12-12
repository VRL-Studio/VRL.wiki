#####How can I make directories (and possibly _only_ directories) selectable in the `"load-dialog"` representation style?

Use the `"load-folder-dialog"`style.

#####Is it possible to supply a keyword=value option for the `"selection"` representation style which will select a specific index of the given selectables, e.g.: `options="selected=1"`?

No (not yet, anyway).

#####How can I access automatically generated UI elements from the function whose arguments define them? (Examples: Correct unreasonable parameters provided by the user; enable/disable elements depending on a checkbox)

A VRL component can request access to UI elements. Since the current version of VRL (`0.4.2.x`) uses Swing as UI toolkit one can use everything provided by Swing, e.g., enable/disable UI elements.

> **NOTE** Interacting with the UI directly is not recommended! Only use it if absolutely necessary. Future versions of VRL may use a different UI toolkit (we have plans to migrate from Swing to JavaFX). Compatibility is not guaranteed!

**Example 1: (Accessing Object Representations)**

    @ComponentInfo(name="Object Representation Sample", category="Custom")
    class ObjectRepresentationSample implements Serializable {
    
      private static final long serialVersionUID=1;
    
        @OutputInfo(name="Object Name")
        public String accessUI(ObjectRequest oReq){
          
          DefaultObjectRepresentation d = oReq.getObject();
          d.setBorder( VSwingUtil.createDebugBorder() )
          return oReq.getObject().getName();
        }
    }

[[resources/img/accessing-orep-01.png|alt=<br>Accessing Object Representations|align=center|width=450px]]


**Example 2: (Accessing Method Representations)**

    @ComponentInfo(name="Method Representation Sample", category="Custom")
    class MethodRepresentationSample implements Serializable {
    
      private static final long serialVersionUID=1;
    
        @MethodInfo(valueName = "MethodName", hide=false)
        public String accessUI(MethodRequest mReq){
    
          DefaultMethodRepresentation mRep = mReq.getMethod();
          mRep.setSelected(true)
          
          return mReq.getObject().getName();
        }
    
        @MethodInfo(hide=false)
        public void anotherMethod() {}
    }


[[resources/img/accessing-mrep-01.png|alt=<br>Accessing Method Representations|align=center|width=450px]]

**Example 2: (Accessing Type Representations)**

    @ComponentInfo(name="Type Representation Sample", category="Custom")
    class TypeRepresentationSample implements Serializable {
    
      private static final long serialVersionUID=1;
    
        @MethodInfo(valueName="Input Value", hide=false)
        public String accessUI(MethodRequest mReq, 
        @ParamInfo(name="", style="default", options="value=1") int value){
    
          DefaultMethodRepresentation mRep = mReq.getMethod();
    
          // param 0 = mReq, param 1 = value
          TypeRepresentationBase tRep = mRep.getParameter(1)
          tRep.setSelected(true)
          
          return tRep.getValue();
        }
    
        @MethodInfo(hide=false)
        public void anotherMethod() {}
    }

[[resources/img/accessing-trep-01.png|alt=<br>Accessing Type Representations|align=center|width=450px]]