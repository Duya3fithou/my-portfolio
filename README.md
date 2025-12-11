# Portfolio Website - Dark Mode 🌙

Portfolio website chuyên nghiệp với dark mode (OLED) được thiết kế theo UI/UX best practices.

## 🎨 Design System

### Colors
- **Primary**: #18181B (zinc-900)
- **Secondary**: #3F3F46 (zinc-700)
- **Accent/CTA**: #2563EB (blue-600)
- **Background**: #000000 (deep black)
- **Text**: White (#FFFFFF) / Light grey
- **Border**: #3F3F46 (zinc-800)

### Typography
- **Headings**: Poppins (400, 500, 600, 700)
- **Body**: Open Sans (300, 400, 500, 600, 700)
- **Google Fonts**: Tích hợp sẵn

### Style
- Dark Mode (OLED) - High contrast, eye-friendly
- Minimal glow effects
- Smooth transitions (200ms)
- WCAG AAA accessibility

## 🚀 Tính năng

### Navigation
- Floating navbar với backdrop blur
- Responsive mobile menu
- Smooth scroll đến các sections

### Sections
1. **Hero**: Giới thiệu tên, vai trò với glow effect
2. **Projects**: Grid 6 dự án với hover effects
3. **Skills**: Hiển thị công nghệ/công cụ
4. **About**: Giới thiệu + thống kê
5. **Contact**: Form liên hệ + social links
6. **Footer**: Copyright & links

### Responsive Design
- Mobile: 320px+
- Tablet: 768px+
- Desktop: 1024px+
- Large Desktop: 1440px+

## 📦 Cài đặt

### Yêu cầu
- Trình duyệt web hiện đại (Chrome, Firefox, Safari, Edge)
- Kết nối internet (cho Google Fonts & Tailwind CDN)

### Sử dụng

1. **Mở file HTML**
   ```bash
   # Mac/Linux
   open index.html
   
   # Windows
   start index.html
   ```

2. **Hoặc dùng Live Server**
   ```bash
   # Nếu có Python
   python3 -m http.server 8000
   
   # Hoặc dùng VS Code Live Server extension
   ```

3. **Truy cập**: `http://localhost:8000`

## ✏️ Tùy chỉnh

### 1. Thông tin cá nhân

Thay đổi các thông tin sau trong `index.html`:

```html
<!-- Line ~40: Logo -->
<a href="#" class="...">Portfolio</a>

<!-- Line ~82: Tên -->
<h1 class="...">Your Name</h1>

<!-- Line ~87: Vai trò -->
<p class="...">Creative Developer & Designer</p>

<!-- Line ~92: Mô tả -->
<p class="...">Tôi tạo ra những trải nghiệm số...</p>
```

### 2. Dự án

Chỉnh sửa project cards (bắt đầu từ line ~135):

```html
<div class="group bg-zinc-900...">
    <!-- Gradient background -->
    <div class="aspect-video bg-gradient-to-br from-blue-600 to-blue-800">
    
    <!-- Tags -->
    <span>Web App</span>
    <span>React</span>
    
    <!-- Tên dự án -->
    <h3>E-Commerce Platform</h3>
    
    <!-- Mô tả -->
    <p>Nền tảng thương mại điện tử...</p>
</div>
```

### 3. Skills

Thêm/sửa skill cards (bắt đầu từ line ~410):

```html
<div class="bg-zinc-900...">
    <div class="w-12 h-12 bg-blue-600/20...">
        <!-- SVG icon -->
    </div>
    <h3>React</h3>
</div>
```

### 4. About Section

Chỉnh sửa thông tin (line ~545):

```html
<p>Xin chào! Tôi là một...</p>

<!-- Stats -->
<div class="text-3xl...">50+</div>
<div class="text-sm...">Dự án</div>
```

### 5. Social Links

Thêm links thật (line ~650):

```html
<a href="https://facebook.com/yourprofile">
<a href="https://twitter.com/yourprofile">
<a href="https://linkedin.com/in/yourprofile">
<a href="https://github.com/yourusername">
```

## 🎨 Thay đổi màu sắc

### Option 1: Sửa Tailwind Config

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: '#YOUR_COLOR',
                secondary: '#YOUR_COLOR',
                accent: '#YOUR_COLOR',
            }
        }
    }
}
```

### Option 2: Sử dụng Tailwind classes khác

Thay thế các class như:
- `bg-blue-600` → `bg-purple-600`
- `text-blue-500` → `text-green-500`
- `border-blue-600` → `border-pink-600`

## 🔧 Tips & Tricks

### 1. Thay đổi hình ảnh dự án

Thay thế gradient background bằng hình ảnh thật:

```html
<!-- Từ -->
<div class="aspect-video bg-gradient-to-br from-blue-600 to-blue-800">

<!-- Thành -->
<div class="aspect-video">
    <img src="path/to/your/image.jpg" 
         alt="Project name" 
         class="w-full h-full object-cover">
</div>
```

### 2. Thêm hình ảnh About Section

```html
<!-- Line ~535 -->
<div class="aspect-square bg-gradient-to-br from-blue-600 to-purple-600 rounded-2xl">
    <img src="path/to/your/photo.jpg" 
         alt="Your name" 
         class="w-full h-full object-cover rounded-2xl">
</div>
```

### 3. Tích hợp form thật

Thay thế form HTML bằng form service như:
- **Formspree**: https://formspree.io
- **Netlify Forms**: https://www.netlify.com/products/forms
- **Google Forms**: Embed Google Form

Example với Formspree:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px - 1440px
- **Large**: > 1440px

Tailwind breakpoints:
- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px

## ♿ Accessibility

- ✅ WCAG AAA contrast ratios
- ✅ Keyboard navigation support
- ✅ Focus states visible
- ✅ `prefers-reduced-motion` support
- ✅ Semantic HTML
- ✅ Smooth scroll with offset for fixed navbar

## 🚀 Deployment

### GitHub Pages

1. Push code lên GitHub repo
2. Settings → Pages
3. Source: main branch
4. Your site is live at: `https://username.github.io/repo-name`

### Netlify

1. Drag & drop folder vào https://app.netlify.com/drop
2. Hoặc connect GitHub repo
3. Deploy!

### Vercel

```bash
npm i -g vercel
vercel
```

## 📚 Resources

- **Tailwind CSS**: https://tailwindcss.com/docs
- **Google Fonts**: https://fonts.google.com
- **Heroicons**: https://heroicons.com
- **Coolors**: https://coolors.co (color palettes)
- **UI/UX Checklist**: Pre-delivery checklist included

## 📝 License

Free to use for personal and commercial projects.

## 🤝 Credits

- Design System: UI-UX-Pro-Max workflow
- Icons: Heroicons (SVG)
- Fonts: Google Fonts (Poppins, Open Sans)
- Framework: Tailwind CSS

---

Made with ❤️ by Your Name
