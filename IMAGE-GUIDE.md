# 📸 Image Placement Guide

## Where to Add Images to Your Landing Page

---

## 🎯 IMAGE #1: Zeina's Professional Headshot (HERO)

**Location:** Lines 234-244 in `index.html`

### Current Code:
```html
<div class="aspect-[3/4] bg-gradient-to-br from-magenta-200 to-pink-200 rounded-3xl shadow-2xl overflow-hidden">
    <div class="w-full h-full flex items-center justify-center bg-gray-100">
        <div class="text-center p-8">
            <div class="w-16 h-16 bg-magenta rounded-full mx-auto mb-4 flex items-center justify-center">
                <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z" clip-rule="evenodd"/>
                </svg>
            </div>
            <p class="text-gray-600 font-semibold">Your professional<br>headshot here</p>
        </div>
    </div>
</div>
```

### Replace With:
```html
<div class="aspect-[3/4] bg-gradient-to-br from-magenta-200 to-pink-200 rounded-3xl shadow-2xl overflow-hidden">
    <img src="images/zeina-headshot.jpg" 
         alt="Zeina Jaber - Real Estate Agent"
         class="w-full h-full object-cover object-center">
</div>
```

### Image Requirements:
- **Format:** JPG or PNG
- **Recommended size:** 800px x 1000px (portrait)
- **Aspect ratio:** 3:4 (portrait)
- **File name:** `zeina-headshot.jpg`
- **Style:** Professional headshot, preferably with transparent or clean background
- **Tip:** Use a cutout/removed background for best effect

---

## 🏠 IMAGE #2: Property Photo - Dearborn Home

**Location:** Lines 507-514 in `index.html`

### Current Code:
```html
<div class="aspect-[4/3] bg-gray-200 relative overflow-hidden">
    <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
    <div class="absolute bottom-4 left-4 right-4">
        <div class="bg-magenta text-white px-3 py-1 rounded-full text-xs font-bold inline-block mb-2">SOLD IN 12 DAYS</div>
        <h3 class="text-white font-black text-xl">Dearborn</h3>
        <p class="text-white/80 text-sm">3 BD • 2 BA • 1,850 sq ft</p>
    </div>
</div>
```

### Replace With:
```html
<div class="aspect-[4/3] bg-gray-200 relative overflow-hidden">
    <img src="images/property-dearborn.jpg" 
         alt="Sold property in Dearborn"
         class="w-full h-full object-cover">
    <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
    <div class="absolute bottom-4 left-4 right-4">
        <div class="bg-magenta text-white px-3 py-1 rounded-full text-xs font-bold inline-block mb-2">SOLD IN 12 DAYS</div>
        <h3 class="text-white font-black text-xl">Dearborn</h3>
        <p class="text-white/80 text-sm">3 BD • 2 BA • 1,850 sq ft</p>
    </div>
</div>
```

### Image Requirements:
- **Format:** JPG
- **Recommended size:** 800px x 600px
- **Aspect ratio:** 4:3 (landscape)
- **File name:** `property-dearborn.jpg`
- **Style:** Exterior photo of sold home, professional quality

---

## 🏠 IMAGE #3: Property Photo - Canton Home

**Location:** Lines 532-539 in `index.html`

### Current Code:
```html
<div class="aspect-[4/3] bg-gray-200 relative overflow-hidden">
    <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
    <div class="absolute bottom-4 left-4 right-4">
        <div class="bg-magenta text-white px-3 py-1 rounded-full text-xs font-bold inline-block mb-2">MULTIPLE OFFERS</div>
        <h3 class="text-white font-black text-xl">Canton</h3>
        <p class="text-white/80 text-sm">4 BD • 2.5 BA • 2,200 sq ft</p>
    </div>
</div>
```

### Replace With:
```html
<div class="aspect-[4/3] bg-gray-200 relative overflow-hidden">
    <img src="images/property-canton.jpg" 
         alt="Sold property in Canton"
         class="w-full h-full object-cover">
    <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
    <div class="absolute bottom-4 left-4 right-4">
        <div class="bg-magenta text-white px-3 py-1 rounded-full text-xs font-bold inline-block mb-2">MULTIPLE OFFERS</div>
        <h3 class="text-white font-black text-xl">Canton</h3>
        <p class="text-white/80 text-sm">4 BD • 2.5 BA • 2,200 sq ft</p>
    </div>
</div>
```

### Image Requirements:
- **Format:** JPG
- **Recommended size:** 800px x 600px
- **Aspect ratio:** 4:3 (landscape)
- **File name:** `property-canton.jpg`
- **Style:** Exterior photo of sold home

---

## 🏠 IMAGE #4: Property Photo - Livonia Home

**Location:** Lines 557-564 in `index.html`

### Current Code:
```html
<div class="aspect-[4/3] bg-gray-200 relative overflow-hidden">
    <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
    <div class="absolute bottom-4 left-4 right-4">
        <div class="bg-magenta text-white px-3 py-1 rounded-full text-xs font-bold inline-block mb-2">SOLD IN 9 DAYS</div>
        <h3 class="text-white font-black text-xl">Livonia</h3>
        <p class="text-white/80 text-sm">3 BD • 2 BA • 1,650 sq ft</p>
    </div>
</div>
```

### Replace With:
```html
<div class="aspect-[4/3] bg-gray-200 relative overflow-hidden">
    <img src="images/property-livonia.jpg" 
         alt="Sold property in Livonia"
         class="w-full h-full object-cover">
    <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
    <div class="absolute bottom-4 left-4 right-4">
        <div class="bg-magenta text-white px-3 py-1 rounded-full text-xs font-bold inline-block mb-2">SOLD IN 9 DAYS</div>
        <h3 class="text-white font-black text-xl">Livonia</h3>
        <p class="text-white/80 text-sm">3 BD • 2 BA • 1,650 sq ft</p>
    </div>
</div>
```

### Image Requirements:
- **Format:** JPG
- **Recommended size:** 800px x 600px
- **Aspect ratio:** 4:3 (landscape)
- **File name:** `property-livonia.jpg`
- **Style:** Exterior photo of sold home

---

## 📁 File Structure

Create this folder structure:

```
Client Zeina Jaber/
├── index.html
├── images/
│   ├── zeina-headshot.jpg      (800x1000px)
│   ├── property-dearborn.jpg   (800x600px)
│   ├── property-canton.jpg     (800x600px)
│   └── property-livonia.jpg    (800x600px)
```

---

## 🚀 Quick Setup Steps

### Step 1: Create Images Folder
```bash
mkdir images
```

### Step 2: Add Your Images
Place your 4 images in the `images/` folder with the exact names:
- `zeina-headshot.jpg`
- `property-dearborn.jpg`
- `property-canton.jpg`
- `property-livonia.jpg`

### Step 3: Edit index.html
Replace the 4 sections shown above (search for "bg-gray-200" to find them quickly)

### Step 4: Test
Open `index.html` in your browser to see the images!

---

## 💡 Pro Tips

### Image Optimization
1. **Compress images** before uploading (use TinyPNG.com or similar)
2. **Target file size:** Under 200KB per image for fast loading
3. **Use JPG** for photos (not PNG unless you need transparency)

### Headshot Tips
- Use professional photographer if possible
- Good lighting, clean background
- Eye contact with camera
- Professional but approachable
- Consider removing background for modern look

### Property Photo Tips
- Shoot during "golden hour" (early morning or late afternoon)
- Clear, sunny day
- Make sure home looks its best
- Wide-angle lens works well
- Include landscaping in frame

### Need Stock Photos?
If you don't have real photos yet, use:
- **Unsplash.com** (free, high-quality)
- **Pexels.com** (free)
- Search for: "modern house exterior", "professional headshot"

---

## ✅ Checklist

- [ ] Create `images/` folder
- [ ] Add Zeina's headshot (800x1000px)
- [ ] Add Dearborn property photo (800x600px)
- [ ] Add Canton property photo (800x600px)
- [ ] Add Livonia property photo (800x600px)
- [ ] Update line 234 (hero headshot)
- [ ] Update line 507 (property 1)
- [ ] Update line 532 (property 2)
- [ ] Update line 557 (property 3)
- [ ] Test in browser
- [ ] Verify images load correctly
- [ ] Check mobile view

---

## 🆘 Troubleshooting

**Images not showing?**
1. Check file names match exactly (case-sensitive)
2. Verify images are in `/images/` folder
3. Try full path: `src="./images/zeina-headshot.jpg"`
4. Open browser console (F12) to see errors

**Images look stretched?**
- Make sure you're using the correct aspect ratios
- Use `object-cover` class (already included)

**Images too large?**
- Compress with TinyPNG.com
- Resize to recommended dimensions
- Target < 200KB per file

---

**Need help?** Just ask!
