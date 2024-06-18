# Custom themes

To allow customization without sacrificing accessibility, Open Virtual Tours offers five different themes ('default', 'techno', 'sweet', 'education' and 'fantasy') in light and dark mode. While the main theme is set by the administrators, the light and dark mode can be toggled on and off by each end user. 

## Design

The themes have been designed to cover a wide range of possible use cases for the application.

<img src="https://github.com/CarlaCGDM/open-virtual-tours/assets/92323990/b9af04d0-d5d7-4731-857f-a25f223aa101" width="300" />
<img src="https://github.com/CarlaCGDM/open-virtual-tours/assets/92323990/781e20e7-eaef-4337-b4f3-dd13f1ee8c1e" width="300" />
<img src="https://github.com/CarlaCGDM/open-virtual-tours/assets/92323990/938d760b-27e3-4aa1-8b17-006046f6a2f9" width="300" />
<img src="https://github.com/CarlaCGDM/open-virtual-tours/assets/92323990/537f08a1-3a6c-4072-88a5-42d265861c5a" width="300" />
<img src="https://github.com/CarlaCGDM/open-virtual-tours/assets/92323990/af1bba3f-6c22-4230-9ce1-8b5f09e703a1" width="300" />





## Backend

For better scalability, the theme configuration values will be stored in the backend of the application. The css parameters that will be affected by each theme are:

- Font
- Main color
- Secondary color
- Tertiary color
- Border thickness
- Border radius

And in the configuration singleton we will store the ID of the currently chosen theme under 'tourTheme'. 

## Frontend

To conditionally load css styles, we will use styled-components in the four components that will be affected by our different themes (the main welcome screen, the title annotations, the info cards, and the footer.)