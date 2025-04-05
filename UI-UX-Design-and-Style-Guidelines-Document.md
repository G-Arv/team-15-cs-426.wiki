# Color Schemes
## Color Palette

- White: #FFFFFF
- Ghost white: #F4F7FE
- Powder Blue: #A3AED0
- Blue: #4318FF
- Delft Blue: #2B3674

![image](https://github.com/user-attachments/assets/e26fc254-9888-49cb-901a-ae6338008881)

## Typography

- Title: DM Sans

![image](https://github.com/user-attachments/assets/d9767f40-0e27-4bf2-a718-dc5465deb44d)

- Regular Text: Roboto Flex

![image](https://github.com/user-attachments/assets/cfd47f24-eb09-4596-a320-70f654282f23)

# Component Behavior

## On hover

- There are two behaviors on a hovered interactive element:

1. Drop shadows

Drop shadows (0 3px 3px rgb(0 0 0 / 0.12)) are added when hovering on a card. For example:

![image](https://github.com/user-attachments/assets/bfa34a50-7112-4d20-bef3-7b0c35f3bf1c)

2. Changing background color

Changing background color to primary color. For example, on the sidebar:

![image](https://github.com/user-attachments/assets/dfabc453-fb8d-479d-a722-f721dca87811)

## On Selected

1. Border color change

For a certain card component, when selected, the card border changes to indicate selection.

![image](https://github.com/user-attachments/assets/718de1ef-80c5-41e1-a107-7636154f847c)

2. Background color change

For a toggle button, when selected, the button's background color changes to indicate selection.

![image](https://github.com/user-attachments/assets/bf63a687-035c-4d88-901e-8e7bc79d5269)

![image](https://github.com/user-attachments/assets/21630189-d918-4de3-99f0-658050cdf900)

# Accessibility Standards

## Color and contrast

"Color and contrast can be used to help users see and interpret your app’s content, interact with the right elements, and understand actions." - Google's Material Design (Accessibility Design).

Text and background color contrast pass the 3:1 color contrast ratio for each cluster and groups. For example, selection and non-selection: 

![image](https://github.com/user-attachments/assets/b577c6d6-5c19-4d79-8e25-1b54bfb52de2)

Essential and Non-essential text achieve a 4.5:1 color contrast ratio for small text. There are no distinguishable essential and non-essential large texts.

![image](https://github.com/user-attachments/assets/1f53683d-51d3-431b-8bf7-af8003cfd0dc)

# Responsive Design Considerations

- Containers and elements each use media queries to adjust sizes based on device size.
- Avoid using explicit size definition, instead use more relative sizing.