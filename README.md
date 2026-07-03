# RGB Color Game

## Project Overview

The RGB Color Game is an interactive web-based application designed to help users develop their understanding of RGB (Red, Green, Blue) color values and how they combine to create different colors. The game presents players with an RGB color code and challenges them to identify the corresponding color from a selection of colored squares. https://adavid823.github.io/color/

## Purpose and Objectives

### Educational Goals
- **Color Theory Understanding**: Help users learn how RGB values (0-255) combine to create different colors
- **Visual Recognition**: Improve the ability to associate numeric RGB values with visual color representations
- **Interactive Learning**: Provide an engaging, hands-on approach to learning color concepts

### Technical Objectives
- Demonstrate fundamental web development concepts using vanilla JavaScript
- Implement DOM manipulation and event handling
- Showcase CSS styling and responsive design principles
- Create a user-friendly interactive interface

## Features

### Game Mechanics
- **RGB Color Display**: Shows a target RGB color code (e.g., "rgb(123, 45, 67)")
- **Color Squares**: Displays multiple colored squares (3 in easy mode, 6 in hard mode)
- **Interactive Selection**: Players click on squares to guess the correct color
- **Immediate Feedback**: 
  - Correct guess: All squares change to the target color, header background changes
  - Incorrect guess: The clicked square fades to dark gray, "Try Again" message appears
- **Difficulty Levels**: 
  - Easy Mode: 3 color options
  - Hard Mode: 6 color options
- **Reset Functionality**: "New Colors" button generates a fresh game with new random colors

### User Interface
- **Modern Design**: Gradient backgrounds, smooth transitions, and hover effects
- **Responsive Layout**: Centered container with adaptive square sizing
- **Visual Feedback**: Color changes, text messages, and button states
- **Accessibility**: Clear visual indicators and intuitive controls

## Technical Implementation

### Technologies Used
- **HTML5**: Semantic markup and structure
- **CSS3**: Styling, gradients, transitions, and responsive design
- **Vanilla JavaScript**: Game logic, DOM manipulation, and event handling

### Key Components

#### HTML Structure
- Header section with game title and RGB color display
- Control bar with difficulty buttons and reset functionality
- Game container with color square elements
- Message display area for user feedback

#### CSS Styling
- Linear gradient background for modern aesthetic
- Flexbox layout for responsive design
- CSS transitions for smooth color changes and hover effects
- Box shadows and transforms for depth and interactivity
- Custom button styling with hover states

#### JavaScript Logic
- **Color Generation**: `generateRandomColors(num)` creates array of random RGB colors
- **Color Selection**: `pickColor()` randomly selects target color from array
- **RGB Value Generation**: `ThreeRandomValues()` generates random R, G, B values (0-255)
- **Event Handling**: Click events on squares and buttons
- **Game State Management**: Tracks current difficulty, colors, and game status
- **DOM Manipulation**: Updates square colors, messages, and header background

### Algorithm Details

1. **Initialization**: Generate 6 random RGB colors, select one as target
2. **Color Generation**: For each color, generate three random integers (0-255) for R, G, B
3. **User Interaction**: 
   - On square click, compare clicked color with target color
   - If match: Change all squares to target color, update header, show success message
   - If no match: Fade clicked square, show "Try Again" message
4. **Difficulty Switch**: 
   - Easy: Show first 3 squares, hide remaining
   - Hard: Show all 6 squares
5. **Reset**: Generate new colors, reset all visual states

## File Structure

```
ColorGame-master/
├── index.html          # Main HTML structure
├── colorGame.css       # Styling and visual design
├── colorGame.js        # Game logic and interactivity
└── README.md          # Project documentation
```

## How to Run

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Installation
1. Download or clone the project files
2. Open `index.html` in a web browser
3. Alternatively, use a local server:
   - Using Python: `python -m http.server`
   - Using Node.js: `npx http-server`
   - Using PHP: `php -S localhost:8000`

### Usage
1. The game starts in Hard mode by default
2. Read the RGB color code displayed in the header
3. Click on the colored square that matches the RGB code
4. Receive immediate feedback on your guess
5. Use "Easy" or "Hard" buttons to change difficulty
6. Click "New Colors" to start a new round

## Educational Value

### Learning Outcomes
- Understanding RGB color model and numeric color representation
- Recognition of how different RGB combinations produce specific colors
- Development of visual color discrimination skills
- Exposure to web development concepts and practices

### Potential Extensions
- Add HSL or HEX color modes
- Implement timed challenges
- Add score tracking and statistics
- Include color theory tutorials
- Create mobile-responsive touch controls

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Opera

## Development Notes

### Code Quality
- Clean, readable JavaScript with descriptive function names
- Modular functions for color generation and game logic
- Consistent naming conventions
- Commented code for clarity

### Performance Considerations
- Minimal DOM manipulation for smooth performance
- CSS transitions instead of JavaScript animations
- Efficient color generation algorithms
- No external dependencies for fast loading

### Troubleshooting
- **Color Display Issue**: If colors are not displaying properly, ensure the CSS uses float layout for squares (not flexbox) and the container has `overflow: hidden` to properly contain floated elements
- **Browser Compatibility**: Test in multiple browsers as CSS rendering may vary
- **JavaScript Errors**: Check browser console for any runtime errors

## Conclusion

The RGB Color Game successfully combines educational content with engaging gameplay to teach users about RGB color values. The project demonstrates effective use of fundamental web technologies to create an interactive learning experience. The modern, responsive design ensures accessibility across different devices, while the clean code structure provides a solid foundation for future enhancements.

## References

- RGB Color Model: https://en.wikipedia.org/wiki/RGB_color_model
- MDN Web Docs: https://developer.mozilla.org/
- CSS Gradients: https://developer.mozilla.org/en-US/docs/Web/CSS/gradient

