# WinwheelF

Interactive prize wheel (wheel of fortune) built with HTML5 Canvas.

## 🎮 Live Demo

**[https://dunkal.github.io/WinwheelF/](https://dunkal.github.io/WinwheelF/)**

## 📸 Preview

![WinwheelF Demo](preview.gif)

## ⚙️ Wheel Configuration

```javascript
let theWheel = new Winwheel({
	numSegments: 8, // Number of segments
	outerRadius: 160, // Wheel radius
	drawMode: 'segmentImage', // Mode: images in segments
	segments: [
		// Segment configuration
		{ image: 'img/...', text: 'Prize name' }
		// ...
	],
	animation: {
		type: 'spinToStop', // Animation type
		duration: 5, // Duration (seconds)
		spins: 8, // Number of full rotations
		callbackFinished: alertPrize
	}
})
```
