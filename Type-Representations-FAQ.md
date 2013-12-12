####How can I make directories (and possibly _only_ directories) selectable in the `"load-dialog"` representation style?

Use the `"load-folder-dialog"`style.

####Is it possible to supply a keyword=value option for the `"selection"` representation style which will select a specific index of the given selectables, e.g.: `options="selected=1"`?

No (not yet, anyway).

####How can I access automatically generated UI elements from the function whose arguments define them? (Examples: Correct unreasonable parameters provided by the user; enable/disable elements depending on a checkbox)

A VRL component can request access to UI elements. 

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

[[resources/img/accessing-orep-01.png|align=center]]

![Accessing Object Representations](resources/img/accessing-orep-01.png)

    
