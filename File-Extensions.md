You can create register custom file extensions to assign an icon to a file that shows within a file browser. It also allows your application to open the file when it is opened.

## Example
    FileExtensionManager.get().registerExtension(new FileExtension("note",new ResourceLocation(MOD_ID,"note")));