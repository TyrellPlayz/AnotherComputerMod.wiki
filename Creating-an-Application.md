An Application is a type of window content that handles layers.

## Creating an application class
You just need to extend Application to create an application class.

See [Application](https://github.com/TyrellPlayz/AnotherComputerMod/wiki/Application) for more details or see apps already within the mod.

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
You register an application as an ApplicationType like you would a block or item. All that is required is a registry name and the applications class. NOTE: DeferredRegister does not work

### Example

    public class ModApplicationTypes {
    
        private static final List<ApplicationType<?>> TYPES = new ArrayList<>();
    
        public static ApplicationType<SettingsApplication> EXAMPLE_APP = register("example_mod:example_application", ExampleApplication.class);
    
        private static <T extends Application> ApplicationType<T> register(String id, Class<T> applicationClass) {
            ApplicationType<T> applicationType = new ApplicationType<>(applicationClass);
            applicationType.setRegistryName(new ResourceLocation(id));
            TYPES.add(applicationType);
            return applicationType;
        }
    
        @SubscribeEvent
        public static void registerTypes(RegistryEvent.Register<ApplicationType<?>> event) {
            TYPES.forEach((applicationType) -> event.getRegistry().register(applicationType));
        }
    
    }
