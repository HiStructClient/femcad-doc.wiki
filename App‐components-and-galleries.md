# app-component-space-settings
This is app component with basic settings and list of galleries available in particular components.
Part of those settings are automatically loaded into components within initialTrigger. Galleries are from components read via this app-component.

## Settings
There are two types of settings: features / defaults
Those settings are realized via first two buttons. Some of those settings are visible for +Admin only

![image](https://github.com/user-attachments/assets/c7c933dd-8ca1-4ec6-a36e-64e190619b4d)

- It is possible to define which models are available in components
![image](https://github.com/user-attachments/assets/918e5aa7-edd9-4901-92cf-9e29d4804836)

General json switches in this chapter enable to create specific settings without neccessity to create input items in construct for them. It is intended mainly for customizations.

- It is possible to define which main navigation items are visible in component
![image](https://github.com/user-attachments/assets/73a41d19-523d-4da7-a3eb-33b4a9e69e54)

- Available reports van be switched ON/OFF here
![image](https://github.com/user-attachments/assets/74750e3a-9eac-4390-825c-82b6c0fd4fbd)


## Galleries
Galleries enable to read databases of materials or models from app-components. app-component-space-settings works as proxy redirecting requests for gallery items from component to particular gallery app-components.

There are several types of galleries: 2D / 1D / model / surface. Based on dimensions of items in those galleries. 2D galleries are mainly for sheeting items (panels, TR plates, ...). 1D galleries are for beam-lime materials (flashing, sections of secondary structure). Models galleries contain models or openings and surface galleries contains definition of colors or textures.

Each type of gallery is further split to set of predefined galleries by their intended usage. They are the referenced from source code used gallery specific identifier (parameter) which is used for reading of gallery items from app-component.

### 2D galleries:
- roof  (roofGallerySettings)
- wall  (wallGallerySettings)
- slab  (slabGallerySettings)
- solid wall  (solidWallGallerySettings)

### 1D galleries
- flashing  (flashingGallerySettings)
- girts  (girtsGallerySettings)
- purlins  (purlinsGallerySettings)

### model galleries
- openings  (openingGallerySettings)
- accessories  (accessoryGallerySettings)

### surface galleries
- general  (surfacesGeneralGallerySettings)
- primary structure  (surfacesPrimaryGallerySettings)
- window  (surfacesWindowGallerySettings)
- door (surfacesDoorGallerySettings)

Besides those predefined galleries, it is possible to define own user galleries for each material type (2D, 1D, model, surface) and then ask for gallery items from those user galleries using functions (idx means index of the user gallery ):
- gallerySettingsFn( idx ) - for 2D materials
- gallery1DSettingsFn( idx )
- modelGallerySettingsFn( idx )
- surfaceGallerySettingsFn( idx )

Those user galleries are intended for specific customizations which can be sone outside of construct( Laumer, ShadeSystems). But it must be ensured that specific e.g. surfaceGallerySettingsFn(5) is available in app-component-space-settings used in the project space.

## Setting up of galleries
At first it is necessary to create separate app-components with databases of materials for specific types of materials using those templates:

![image](https://github.com/user-attachments/assets/6a374d2c-4dfb-4e26-9703-a692db89be99)

**Steps for creation of material specific app-component are:**
- go to app-components managment page and create "custom app-component" - it will create coipy of app-component and register it for current project space
- edit this newly created app-component

**Alternative steps:**
- create component using one of above mentioned templates
- edid newly created conmponent
- register the component to the list of app-components

There can be separate tables (databases) of materials for each usage of material (roof / wall / solid wall) or they can be shared.

Those material specific app-components then needs to be registered in app-component-space-settings

![image](https://github.com/user-attachments/assets/7fd11ac1-70f2-4b98-95e0-e3b9809ae5d5)
![image](https://github.com/user-attachments/assets/c84d2ef2-5d53-4daa-9469-883e5b70171c)


Once material app-components are registered in app-component-space-settings, they can be used as sources of tabes for particular galleries using "Add catagory" button.
![image](https://github.com/user-attachments/assets/ec380164-515b-4dfa-9ce1-983e4928b97c)

Then select specific table. The information are filed automatically.
![image](https://github.com/user-attachments/assets/549d0942-b46e-4047-9371-ee4e965402a0)

It is possible to add more catagories to one gallery
![image](https://github.com/user-attachments/assets/2f1b8785-9071-4c2f-bb0a-d6bb5143347d)







![image](https://github.com/user-attachments/assets/889096de-c141-46cf-b4bf-f898403cf40b)








