Communication with the back end REST service happens (only!) through functions in the `ComponentRegistryClient` object, which as a rule only get called from action functions (defined in the various objects in the `scripts/app/actions` directory) that dispatch events listened to by the stores.

## Representation of component specifications

Component specifications (i.e. the definition of a CMD profile or component) are communicated as XML documents. To deal with these specifications efficiently, they are deserialised into object hierarchies using [Jsonix](https://github.com/highsource/jsonix) using the definition that can be found in `mappings/Component.js`. Using the same definition, an XML structure is generated when sending new or modified specifications to the server.

The retrieval of a component specification, has some **post-processing** that eases processing throughout the rest of the application. First, the spec is **'normalised'** by recursively wrapping all singleton children into arrays. 

Second, all nodes (components, elements, attributes) in the spec get an **ID** so that they can be referenced individually, for example when keeping the expansion state. The logic for this augmentation is implemented in the `SpecAugmenter` object and is applied both when loading existing components and when creating new ones in the editor.