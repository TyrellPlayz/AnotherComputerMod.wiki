You can create register custom file extensions to assign an icon to a file that shows within a file browser. It also allows your application to open the file when it is opened with the file browser to achieve this your application must implement IOpenFile so your application knows what to do when the file is opened. You can see the note application class as an example.

## Example
    FileExtensionManager.get().registerExtension(new FileExtension("note",new ResourceLocation(MOD_ID,"note")));

    FileExtensionManager.get().registerExtension(new FileExtension("example",new ResourceLocation("example_mod","example_application")));