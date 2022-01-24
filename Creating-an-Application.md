An Application is a type of window content that handles layers.

## Creating an application class

### Example

    public class ExampleApplication extends Application {
    
        public Layer mainLayer;
        public Label label;
        public Button button;

        public ExampleApplication() {
            setHasPreferences(true);
        }
    
        @Override
        public void onLoad() {
            super.onLoad();
            mainLayer = new Layer(this,100,100);
    
            label = new Label(2,2,"Hello World");
            mainLayer.addComponent(label);
    
            button = new Button(2,22, Icons.CHECK_MARK, "Press me!!");
            button.setClickListener(i -> {
                System.out.println("Pressed");
            });
            mainLayer.addComponent(button);
    
            setActiveLayer(mainLayer);
        }
    
    }

## Creating an application manifest file

See [Application Manifest](https://github.com/TyrellPlayz/AnotherComputerMod/wiki/Application-Manifest)

## Registering an application
You register an application as an ApplicartionType

### Example

    public class ModApplicatioonTypes {
    
        private static final List<ApplicationType<?>> TYPES = new ArrayList<>();
    
        public static ApplicationType<SettingsApplication> EXAMPLE = register("example_app", SettingsApplication.class);
    
        private static <T extends Application> ApplicationType<T> register(String id, Class<T> applicationClass) {
            ApplicationType<T> applicationType = new ApplicationType<>(applicationClass);
            applicationType.setRegistryName(modLoc(id));
            TYPES.add(applicationType);
            return applicationType;
        }
    
        private static ResourceLocation modLoc(String name) {
            return new ResourceLocation(TechCraft.MOD_ID,name);
        }
    
        @SubscribeEvent
        public static void registerTypes(RegistryEvent.Register<ApplicationType<?>> event) {
            TYPES.forEach((applicationType) -> event.getRegistry().register(applicationType));
        }
    
    }
