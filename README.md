# Imperial Star Destroyer - Interactive 3D Visualization

An interactive 3D Star Destroyer model built with React and CSS 3D transforms. Experience the iconic Star Wars vessel with realistic animations, rotating views, and turbolaser effects!

## Features

- **Interactive 3D Model**: Drag to rotate the Star Destroyer in any direction
- **Zoom Control**: Scroll to zoom in and out
- **Animated Effects**: 
  - Glowing engine thrusters with pulsing animation
  - Illuminated bridge windows
  - Turbolaser fire effects
  - Starfield background with twinkling stars
- **Auto-rotation**: The model automatically rotates when not being manipulated
- **Detailed Information**: Technical specifications from Star Wars lore
- **Responsive Design**: Works on desktop and mobile devices

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Navigate to the project directory:
```bash
cd Star-Destroyer-main
```

2. Install dependencies:
```bash
npm install
```

### Running the Application

Start the development server:
```bash
npm run dev
```

The application will open at `http://localhost:5173`

### Building for Production

Create an optimized production build:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Usage

- **Rotate**: Click and drag on the Star Destroyer to rotate it
- **Zoom**: Use mouse wheel to zoom in/out
- **Fire Turbolasers**: Click the "Fire Turbolasers" button to see weapon effects
- **Reset View**: Click "Reset View" to return to the default viewing angle

## Technical Specifications (In-Universe)

- **Length**: 1,600 meters
- **Crew**: 37,085
- **Armament**: 60 turbolaser batteries
- **Fighter Complement**: 72 TIE Fighters
- **Hyperdrive**: Class 2

## Technology Stack

- **React 18.2**: UI framework
- **Vite 5.1**: Build tool and dev server
- **CSS 3D Transforms**: For 3D rendering
- **Canvas API**: For laser effects

## Project Structure

```
Star-Destroyer-main/
├── src/
│   ├── App.jsx          # Main application component
│   ├── App.css          # Styling for the Star Destroyer
│   ├── main.jsx         # React entry point
│   └── index.css        # Global styles
├── index.html           # HTML entry point
├── package.json         # Dependencies and scripts
└── vite.config.js       # Vite configuration
```

## Customization

### Adjusting Rotation Speed

In `App.jsx`, modify the interval value:
```javascript
setRotation(prev => ({ ...prev, y: (prev.y + 0.5) % 360 }));
// Change 0.5 to adjust rotation speed
```

### Changing Colors

In `App.css`, modify the color values:
```css
.hull-top {
  border-bottom: 350px solid #4a4a4a; /* Main hull color */
}
```

### Adding More Effects

The canvas element in `App.jsx` can be extended to add more visual effects like explosions, shields, or additional weapon fire.

## Browser Support

- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

## Known Limitations

- 3D transforms are CSS-based, not WebGL, so very complex models may impact performance
- Mobile drag controls may be less precise than desktop
- Some older browsers may not support all CSS 3D features

## Future Enhancements

- [ ] WebGL rendering for better performance
- [ ] Multiple camera angles
- [ ] Sound effects
- [ ] TIE Fighter launch animations
- [ ] Damage effects
- [ ] Multiple Star Destroyer variants

## Credits

Inspired by the iconic Star Destroyer from the Star Wars universe, created by George Lucas.

## License

This project is for educational and entertainment purposes. Star Wars and all related properties are trademarks of Lucasfilm Ltd.

## Contributing

Feel free to fork this project and submit pull requests for improvements!

---

**May the Force be with you!** ⭐
