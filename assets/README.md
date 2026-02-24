# Assets Directory

This folder contains all visual assets for your portfolio. Here's what goes where:

## 📁 Folder Structure

### `/mockups/`
Add your wireframes and UI mockups for NiyyahMatch here.

**Suggested images:**
- `swipe-view.png` - The main swiping interface
- `match-lock.png` - Screen showing the match lock state
- `chat-interface.png` - Messaging view for active matches
- `profile-setup.png` - User profile creation flow

**Tips:**
- Use PNG or JPG format
- Keep file sizes reasonable (< 500KB per image if possible)
- Consider using 2x resolution for retina displays

### `/screenshots/`
Add screenshots of your working project here.

**Suggested screenshots:**
- `swagger.png` - Swagger UI API documentation
- `api-endpoints.png` - Example API endpoints
- `postman-test.png` (optional) - API testing examples

### `/diagrams/`
Add architecture and technical diagrams here.

**Suggested diagrams:**
- `architecture.png` - Overall system architecture
- `database-schema.png` - Database ERD or schema
- `auth-flow.png` - JWT authentication flow diagram

You can create diagrams using tools like:
- [Excalidraw](https://excalidraw.com/) (free, hand-drawn style)
- [draw.io](https://app.diagrams.net/) (free, professional diagrams)
- [Figma](https://figma.com) (for mockups and wireframes)

## 🔧 Adding Images to Your Portfolio

Once you add images here, update `index.html` to display them:

### Example: Replace mockup placeholder
```html
<!-- Find this section in index.html -->
<div class="mockup-grid">
    <div class="mockup-placeholder">
        <!-- Replace this with: -->
        <img src="assets/mockups/swipe-view.png" alt="NiyyahMatch swipe interface">
    </div>
</div>
```

### Example: Replace screenshot placeholder
```html
<!-- Find this section in index.html -->
<div class="screenshot-placeholder">
    <!-- Replace with: -->
    <img src="assets/screenshots/swagger.png" alt="Swagger API Documentation" style="max-width: 100%; border-radius: 8px;">
</div>
```

## 📝 Notes

- Don't commit overly large files (GitHub has limits)
- Optimize images before adding (use tools like TinyPNG)
- Use descriptive filenames (not just `image1.png`)
- Consider adding alt text for accessibility
