# Recipes Repository

A comprehensive recipe collection with automated management and GitHub Pages deployment support.

## Table of Contents

1. [JSON Schema Documentation](#json-schema-documentation)
2. [Folder Structure](#folder-structure)
3. [Adding Recipes via Automation](#adding-recipes-via-automation)
4. [GitHub Pages Deployment](#github-pages-deployment)
5. [AdSense Setup Guidelines](#adsense-setup-guidelines)

---

## JSON Schema Documentation

### Recipe Schema

All recipes must conform to the following JSON schema structure:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Recipe Schema",
  "description": "Schema for recipe data",
  "required": ["title", "ingredients", "instructions", "servings", "prepTime", "cookTime"],
  "properties": {
    "id": {
      "type": "string",
      "description": "Unique identifier for the recipe (auto-generated)"
    },
    "title": {
      "type": "string",
      "description": "Recipe title",
      "minLength": 1,
      "maxLength": 200
    },
    "description": {
      "type": "string",
      "description": "Short description of the recipe",
      "maxLength": 500
    },
    "category": {
      "type": "string",
      "enum": ["breakfast", "lunch", "dinner", "dessert", "appetizer", "beverage", "snack", "side"],
      "description": "Recipe category"
    },
    "cuisine": {
      "type": "string",
      "description": "Cuisine type (e.g., Italian, Mexican, Asian, etc.)"
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Search and filter tags"
    },
    "servings": {
      "type": "integer",
      "description": "Number of servings",
      "minimum": 1
    },
    "prepTime": {
      "type": "integer",
      "description": "Preparation time in minutes",
      "minimum": 0
    },
    "cookTime": {
      "type": "integer",
      "description": "Cooking time in minutes",
      "minimum": 0
    },
    "totalTime": {
      "type": "integer",
      "description": "Total time in minutes (auto-calculated)",
      "minimum": 0
    },
    "difficulty": {
      "type": "string",
      "enum": ["easy", "medium", "hard"],
      "description": "Difficulty level"
    },
    "ingredients": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["name", "amount", "unit"],
        "properties": {
          "name": {
            "type": "string",
            "description": "Ingredient name"
          },
          "amount": {
            "type": "number",
            "description": "Quantity of ingredient",
            "minimum": 0
          },
          "unit": {
            "type": "string",
            "description": "Unit of measurement (cup, tsp, tbsp, g, ml, oz, lb, etc.)"
          },
          "notes": {
            "type": "string",
            "description": "Additional notes (optional, diced, minced, etc.)"
          }
        }
      },
      "description": "List of ingredients"
    },
    "instructions": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["step", "description"],
        "properties": {
          "step": {
            "type": "integer",
            "description": "Step number",
            "minimum": 1
          },
          "description": {
            "type": "string",
            "description": "Step instructions"
          },
          "timer": {
            "type": "integer",
            "description": "Optional timer in seconds"
          }
        }
      },
      "description": "Cooking instructions"
    },
    "nutrition": {
      "type": "object",
      "properties": {
        "calories": {
          "type": "integer",
          "description": "Calories per serving",
          "minimum": 0
        },
        "protein": {
          "type": "number",
          "description": "Protein in grams"
        },
        "carbs": {
          "type": "number",
          "description": "Carbohydrates in grams"
        },
        "fat": {
          "type": "number",
          "description": "Fat in grams"
        },
        "fiber": {
          "type": "number",
          "description": "Fiber in grams"
        }
      },
      "description": "Nutritional information per serving"
    },
    "notes": {
      "type": "string",
      "description": "Chef's notes or tips"
    },
    "author": {
      "type": "string",
      "description": "Recipe author name"
    },
    "source": {
      "type": "string",
      "description": "Original source or URL"
    },
    "imageUrl": {
      "type": "string",
      "format": "uri",
      "description": "URL to recipe image"
    },
    "createdAt": {
      "type": "string",
      "format": "date-time",
      "description": "Creation timestamp (auto-generated)"
    },
    "updatedAt": {
      "type": "string",
      "format": "date-time",
      "description": "Last update timestamp (auto-generated)"
    }
  }
}
```

### Example Recipe JSON

```json
{
  "id": "recipe-001",
  "title": "Spaghetti Carbonara",
  "description": "A classic Italian pasta dish with creamy sauce",
  "category": "lunch",
  "cuisine": "Italian",
  "tags": ["pasta", "italian", "vegetarian", "quick"],
  "servings": 4,
  "prepTime": 15,
  "cookTime": 20,
  "totalTime": 35,
  "difficulty": "medium",
  "ingredients": [
    {
      "name": "Spaghetti",
      "amount": 1,
      "unit": "lb"
    },
    {
      "name": "Egg yolks",
      "amount": 4,
      "unit": "whole"
    },
    {
      "name": "Parmesan cheese",
      "amount": 2,
      "unit": "cup",
      "notes": "grated"
    }
  ],
  "instructions": [
    {
      "step": 1,
      "description": "Bring a large pot of salted water to boil"
    },
    {
      "step": 2,
      "description": "Add spaghetti and cook until al dente",
      "timer": 900
    }
  ],
  "nutrition": {
    "calories": 450,
    "protein": 18,
    "carbs": 55,
    "fat": 15,
    "fiber": 2
  },
  "notes": "Use room temperature eggs to prevent scrambling",
  "author": "Chef Name",
  "imageUrl": "https://example.com/image.jpg",
  "createdAt": "2025-12-24T12:08:04Z",
  "updatedAt": "2025-12-24T12:08:04Z"
}
```

---

## Folder Structure

```
Recipes/
├── README.md                          # This file
├── .github/
│   └── workflows/
│       ├── add-recipe.yml            # GitHub Action for adding recipes
│       └── deploy.yml                # GitHub Pages deployment workflow
├── docs/                             # GitHub Pages source
│   ├── index.html                    # Main landing page
│   ├── assets/
│   │   ├── css/
│   │   │   └── style.css            # Styling
│   │   ├── js/
│   │   │   ├── app.js               # Main application logic
│   │   │   └── search.js            # Search functionality
│   │   └── images/                  # Recipe images
│   └── recipes/                      # Recipe data directory
│       ├── breakfast/
│       ├── lunch/
│       ├── dinner/
│       ├── dessert/
│       ├── appetizer/
│       ├── beverage/
│       ├── snack/
│       └── side/
├── scripts/
│   ├── validate-recipe.js           # Recipe validation script
│   ├── generate-index.js            # Index generation script
│   └── add-recipe.js                # Recipe addition automation
├── schema/
│   └── recipe-schema.json           # JSON schema definition
└── .gitignore                        # Git ignore rules
```

### Directory Descriptions

- **docs/**: Contains the GitHub Pages website source code
  - `index.html`: Main landing page with search and filters
  - `recipes/`: Organized by category, containing JSON recipe files
  - `assets/`: CSS, JavaScript, and images for the website

- **scripts/**: Automation scripts for recipe management
  - `validate-recipe.js`: Validates recipes against the schema
  - `generate-index.js`: Generates searchable indexes
  - `add-recipe.js`: Automates recipe addition workflow

- **schema/**: Contains the JSON schema definition for validation

- **.github/workflows/**: GitHub Actions for CI/CD
  - Automated recipe validation
  - Automated GitHub Pages deployment

---

## Adding Recipes via Automation

### Method 1: Using GitHub Actions (Recommended)

#### 1. Prepare Your Recipe

Create a recipe following the JSON schema format:

```json
{
  "title": "Your Recipe Title",
  "description": "Brief description",
  "category": "lunch",
  "cuisine": "Italian",
  "tags": ["tag1", "tag2"],
  "servings": 4,
  "prepTime": 15,
  "cookTime": 20,
  "difficulty": "easy",
  "ingredients": [
    {"name": "Ingredient 1", "amount": 1, "unit": "cup"}
  ],
  "instructions": [
    {"step": 1, "description": "First instruction"}
  ]
}
```

#### 2. Create an Issue

Open a new GitHub Issue with the following format:

**Title:** `Add Recipe: [Recipe Name]`

**Body:**
```
## Recipe Submission

```json
[Paste your recipe JSON here]
```
```

#### 3. Automation Workflow

The GitHub Action will:
1. Validate the recipe against the JSON schema
2. Generate a unique recipe ID
3. Add timestamps (createdAt, updatedAt)
4. Categorize the recipe in the appropriate folder
5. Generate an index for search functionality
6. Trigger deployment to GitHub Pages
7. Post a comment on the issue with the result

### Method 2: Direct Pull Request

1. **Fork the repository**
2. **Create a new branch:**
   ```bash
   git checkout -b add-recipe/recipe-name
   ```

3. **Add your recipe file** in the appropriate category folder:
   ```bash
   docs/recipes/[category]/recipe-name.json
   ```

4. **Run validation locally:**
   ```bash
   node scripts/validate-recipe.js docs/recipes/[category]/recipe-name.json
   ```

5. **Commit and push:**
   ```bash
   git add docs/recipes/[category]/recipe-name.json
   git commit -m "Add recipe: Recipe Name"
   git push origin add-recipe/recipe-name
   ```

6. **Create a Pull Request** with description of the recipe

### Method 3: Manual Addition via CLI

```bash
# Navigate to the appropriate category
cd docs/recipes/lunch/

# Create recipe file
cat > pasta-carbonara.json << 'EOF'
{
  "title": "Spaghetti Carbonara",
  ...
}
EOF

# Validate
node ../../scripts/validate-recipe.js pasta-carbonara.json

# Commit
git add pasta-carbonara.json
git commit -m "Add recipe: Spaghetti Carbonara"
git push
```

### Recipe ID Generation

Recipe IDs are auto-generated in the format: `recipe-[timestamp]-[random]`

Example: `recipe-1703415600000-a7f9e2`

---

## GitHub Pages Deployment

### Automatic Deployment

The repository uses GitHub Actions for continuous deployment. Any push to the `main` branch triggers automatic deployment to GitHub Pages.

### Manual Deployment Steps

1. **Ensure GitHub Pages is enabled:**
   - Go to repository Settings → Pages
   - Source: Select "Deploy from a branch"
   - Branch: `main` / folder: `docs`

2. **Build and test locally:**
   ```bash
   # Install dependencies (if any)
   npm install
   
   # Generate indexes
   node scripts/generate-index.js
   
   # Test locally with a simple HTTP server
   python3 -m http.server 8000 --directory docs
   
   # Visit http://localhost:8000
   ```

3. **Deploy:**
   ```bash
   git add .
   git commit -m "Deploy to GitHub Pages"
   git push origin main
   ```

### Deployment Workflow (GitHub Actions)

The `.github/workflows/deploy.yml` file includes:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main
    paths:
      - 'docs/**'
      - '.github/workflows/deploy.yml'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Generate indexes
        run: node scripts/generate-index.js
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs
```

### GitHub Pages URL

Your recipes site will be available at:
```
https://aaravarnav369.github.io/Recipes/
```

---

## AdSense Setup Guidelines

### Prerequisites

- Google AdSense approved account with active ads
- Ad codes/slots from your AdSense account
- Compliance with AdSense policies

### Step 1: Add AdSense Meta Tag

In `docs/index.html`, add the following in the `<head>` section:

```html
<head>
  <!-- ... other meta tags ... -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-YOUR_PUBLISHER_ID"
     crossorigin="anonymous"></script>
</head>
```

Replace `YOUR_PUBLISHER_ID` with your actual AdSense publisher ID.

### Step 2: Add Ad Units

#### In-article Ads (Middle of Content)

```html
<div style="margin: 20px 0;">
  <ins class="adsbygoogle"
       style="display:block; text-align:center;"
       data-ad-layout="in-article"
       data-ad-format="fluid"
       data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
       data-ad-slot="YOUR_AD_SLOT_ID"></ins>
  <script>
     (adsbygoogle = window.adsbygoogle || []).push({});
  </script>
</div>
```

#### Display Ads (Sidebar/Top)

```html
<div style="margin: 20px 0;">
  <ins class="adsbygoogle"
       style="display:block"
       data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
       data-ad-slot="YOUR_AD_SLOT_ID"
       data-ad-format="auto"
       data-full-width-responsive="true"></ins>
  <script>
     (adsbygoogle = window.adsbygoogle || []).push({});
  </script>
</div>
```

#### Link Ads

```html
<ins class="adsbygoogle"
     style="display:block"
     data-ad-format="link"
     data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
     data-ad-slot="YOUR_AD_SLOT_ID"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>
```

### Step 3: Ad Placement Best Practices

1. **Above the Fold:**
   - Place one display ad at the top of recipe pages
   - Recommended size: 728x90 or 970x90

2. **In-Article:**
   - Add one in-article ad after the first ingredient section
   - Improves user experience and ad visibility

3. **Between Recipes:**
   - Link ads between recipe listings
   - Native format for better UX

4. **Sidebar (if applicable):**
   - 300x250 medium rectangle ads
   - 300x600 half-page ads

### Step 4: Configuration Tips

```javascript
// Add to your app.js for better control
window.adsbygoogle = window.adsbygoogle || [];

// Refresh ads when content changes
function refreshAds() {
  (adsbygoogle = window.adsbygoogle || []).push({});
}

// Example: Refresh after recipe loads
function loadRecipe(id) {
  // Load recipe content
  // ...
  refreshAds();
}
```

### Step 5: Compliance & Guidelines

⚠️ **Important AdSense Policies:**

✅ **DO:**
- Place ads in natural, readable locations
- Ensure ads load on every page view
- Monitor ads.txt file configuration
- Comply with content policy
- Use responsive ad units

❌ **DON'T:**
- Click your own ads
- Encourage visitors to click ads
- Place more than 3 display ads above the fold
- Use misleading ad labels
- Mix AdSense with other ad networks without approval
- Place ads on thin content pages
- Use ads.txt incorrectly

### Step 6: Monitoring

1. **AdSense Dashboard:**
   - Review earnings and performance
   - Check for policy violations
   - Monitor ad coverage and CTR

2. **Google Search Console:**
   - Verify site ownership
   - Monitor indexing and traffic

3. **Analytics:**
   - Track user behavior around ads
   - Monitor bounce rates
   - Analyze which ad placements perform best

### Step 7: ads.txt Configuration

Create `docs/ads.txt` file:

```
google.com, pub-YOUR_PUBLISHER_ID, DIRECT, f08c47fec0942fa0
```

This file helps:
- Verify publisher legitimacy
- Reduce ad fraud
- Improve CPM rates

### AdSense Revenue Optimization Tips

1. **Optimize Ad Placements:**
   - Test different positions
   - Monitor which slots generate most revenue
   - Adjust based on performance data

2. **Content Quality:**
   - High-quality recipes attract quality traffic
   - Better traffic = higher CPM rates

3. **Traffic Improvement:**
   - SEO-optimize recipe content
   - Use proper structured data (Schema.org)
   - Share on social media

4. **User Experience:**
   - Don't overwhelm with ads
   - Ensure fast page load times
   - Use responsive design

### Troubleshooting

- **Ads not showing:** Verify publisher ID, check ads.txt, ensure account is approved
- **Low earnings:** Review traffic quality, optimize ad placement, improve content
- **Policy violations:** Review AdSense policies, fix violations, submit for review

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/recipe-name`)
3. Ensure recipes conform to the JSON schema
4. Commit changes (`git commit -m 'Add recipe'`)
5. Push to the branch (`git push origin feature/recipe-name`)
6. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, feature requests, or recipe submissions, please open an issue on GitHub.

---

**Last Updated:** 2025-12-24
