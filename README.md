# Paws & Hearts Shelter Website

A responsive, one-page website for Paws & Hearts Shelter, a local pet shelter. This website showcases the shelter's mission, available pets, volunteer opportunities, and provides a contact form for inquiries.

## Features

- **Responsive Design**: Looks great on all devices
- **Modern UI**: Clean, accessible interface with a pet-friendly color scheme
- **Interactive Elements**: Contact form with client-side validation
- **Performance Optimized**: Fast loading times and smooth animations

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge)
- A code editor (like VS Code, Sublime Text, or Atom)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/pet-shelter-website.git
   cd pet-shelter-website
   ```

2. Open `index.html` in your web browser to view the website locally.

## Project Structure

```
pet-shelter-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── scripts.js          # JavaScript for form validation
├── images/             # Directory for images
└── README.md           # This file
```

## Customization

### Changing Content

- **Text Content**: Edit the text directly in `index.html`
- **Images**: Replace placeholder images in the `images/` directory
- **Colors**: Update the CSS variables in `styles.css` under the `:root` selector

### Adding More Pets

To add more pets to the "Meet Our Friends" section, copy and paste a pet card div and update the information:

```html
<div class="pet-card">
    <div class="pet-image" style="background-color: #color-code;"></div>
    <h3>Pet Name</h3>
    <p>Description of the pet goes here.</p>
</div>
```

## Form Submission

The contact form includes client-side validation. To make it fully functional, you'll need to:

1. Set up a server-side script to handle form submissions
2. Update the form's `action` attribute in `index.html`
3. Configure the form's `method` (POST/GET) as needed

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- Fonts from Google Fonts
- Placeholder images from Unsplash
- Color palette inspired by nature and pet-friendly tones
