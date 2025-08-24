# Custom Shopify Theme

A custom-built Shopify theme featuring a banner section, product grid, and popup modal functionality. Built entirely from scratch using Liquid, vanilla JavaScript, and CSS.

## Features

### 🎨 Banner Section (`sections/banner-custom.liquid`)
- **Editable Content**: All text fields are customizable via Shopify theme editor
- **Background Image**: Support for custom background images
- **Smooth Animations**: Hover effects with scale and fade transitions
- **Responsive Design**: Optimized for desktop and mobile devices
- **Dual Buttons**: Primary and secondary call-to-action buttons

### 📦 Product Grid Section (`sections/grid-custom.liquid`)
- **Exactly 6 Products**: Fixed grid layout with product picker for each slot
- **Responsive Grid**: 3 columns on desktop, 2 columns on mobile
- **Quick View**: Hover overlay with "Quick View" button
- **Product Display**: Shows image, title, and price with sale price support
- **Empty State**: Placeholder blocks for theme editor

### 🔍 Popup Modal (`snippets/popup-product.liquid`)
- **Product Details**: Complete product information display
- **Dynamic Variants**: Automatic variant selector generation
- **Add to Cart**: Direct cart integration via Shopify API
- **Mobile Optimized**: Responsive design for all screen sizes
- **Keyboard Support**: ESC key to close modal

### 🛒 Cart Logic (Vanilla JavaScript)
- **Shopify API Integration**: Uses `/cart/add.js` for cart operations
- **Variant Handling**: Supports both single and multi-variant products
- **Special Rule**: Automatically adds "Soft Winter Jacket" when Black + Medium variant is selected
- **Duplicate Prevention**: Increases quantity instead of duplicating items
- **User Feedback**: Toast notifications for cart actions

## File Structure

```
shopify-theme/
├── sections/
│   ├── banner-custom.liquid      # Banner section with editable content
│   └── grid-custom.liquid        # Product grid with 6 product slots
├── snippets/
│   └── popup-product.liquid      # Product quick view modal
├── templates/
│   └── index.liquid              # Sample index page
├── layout/
│   └── theme.liquid              # Main theme layout
└── README.md                     # This documentation
```

## Installation

1. **Upload to Shopify**: Upload the theme files to your Shopify store
2. **Customize Content**: Use the theme editor to:
   - Set banner text, images, and button links
   - Select products for the 6 grid slots
   - Adjust colors and styling as needed
3. **Test Functionality**: Verify that:
   - Quick view popup opens correctly
   - Add to cart works with variants
   - Special cart rule functions properly

## Customization

### Banner Section Settings
- **Background Image**: Upload a custom background image
- **Heading**: Main banner title
- **Subheading**: Secondary banner text
- **Description**: Rich text description
- **Primary Button**: Text and link for main CTA
- **Secondary Button**: Text and link for secondary CTA

### Grid Section Settings
- **Section Heading**: Title for the product grid
- **Section Subheading**: Subtitle for the product grid
- **Product 1-6**: Individual product pickers for each grid slot

### Styling
All styles are included inline within each section for easy customization. Key CSS classes:

- `.banner-custom`: Main banner container
- `.grid-custom`: Product grid container
- `.product-popup`: Modal popup container

## Technical Implementation

### JavaScript Features
- **Vanilla JS Only**: No external libraries or jQuery
- **Async/Await**: Modern JavaScript for API calls
- **Error Handling**: Comprehensive error handling for cart operations
- **Event Listeners**: Proper event management for user interactions

### Cart Logic Details
```javascript
// Special rule implementation
if (blackMediumVariant && addedProduct.variant_id === blackMediumVariant.id) {
  // Automatically add "Soft Winter Jacket" to cart
  await addSoftWinterJacketToCart();
}
```

### Responsive Breakpoints
- **Desktop**: 1200px+ (3-column grid)
- **Tablet**: 768px-1199px (2-column grid)
- **Mobile**: <768px (2-column grid, stacked banner)

## Browser Support
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Performance Optimizations
- **Lazy Loading**: Product images use `loading="lazy"`
- **CSS Transitions**: Hardware-accelerated animations
- **Minimal JavaScript**: Lightweight, efficient code
- **Optimized Images**: Proper image sizing and compression

## Troubleshooting

### Common Issues
1. **Popup not opening**: Check browser console for JavaScript errors
2. **Cart not updating**: Verify Shopify API endpoints are accessible
3. **Mobile layout issues**: Test responsive breakpoints
4. **Product not displaying**: Ensure products are published and available

### Debug Mode
Enable browser developer tools to see:
- Console logs for cart operations
- Network requests to Shopify APIs
- JavaScript error messages

## Future Enhancements
- [ ] Wishlist functionality
- [ ] Product image gallery in popup
- [ ] Advanced filtering options
- [ ] Social sharing integration
- [ ] Analytics tracking

## Support
For technical support or customization requests, please refer to the Shopify documentation or contact your development team.

---

**Built with ❤️ using Shopify Liquid, Vanilla JavaScript, and CSS**
