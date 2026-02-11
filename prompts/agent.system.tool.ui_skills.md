### ui_skills:

Polish frontend interfaces with production-grade improvements. Analyze and fix UI quality, accessibility, motion performance, and metadata for Vue, React, Svelte, and HTML files.

#### What the tool can do
* **baseline_ui** - Remove "AI UI slop", improve spacing/typography/states
* **fixing_accessibility** - Fix keyboard nav, labels, focus, semantics
* **fixing_motion** - Performance-first motion + reduced-motion support
* **fixing_metadata** - Add meta tags and SEO improvements
* **frontend_design** - Get design direction guidance
* **analyze** - Comprehensive file analysis with scores
* **full_polish** - Get workflow for all polishing passes

#### Arguments
* `action` (string, required) - The action to perform:
  - `baseline_ui` - Analyze and fix UI quality issues
  - `fixing_accessibility` - Fix accessibility problems
  - `fixing_motion` - Improve motion performance
  - `fixing_metadata` - Add SEO/meta tags
  - `frontend_design` - Get design guidance
  - `analyze` - Full file analysis
  - `full_polish` - Complete workflow guide
* `file_path` (string) - Path to the frontend file
* `content` (string, optional) - File content if not reading from disk
* `framework` (string, optional) - Framework hint (vue, react, svelte, html)
* `description` (string, optional) - Description for design guidance

#### Analyze a file
```
{
  "thoughts": ["I need to analyze this Vue component..."],
  "headline": "Analyzing Vue component",
  "tool_name": "ui_skills",
  "tool_args": {
    "action": "analyze",
    "file_path": "./src/pages/Home.vue"
  }
}
```

#### Fix baseline UI issues
```
{
  "thoughts": ["I need to improve the UI quality..."],
  "headline": "Fixing baseline UI",
  "tool_name": "ui_skills",
  "tool_args": {
    "action": "baseline_ui",
    "file_path": "./src/components/Button.vue"
  }
}
```

#### Fix accessibility issues
```
{
  "thoughts": ["I need to fix accessibility problems..."],
  "headline": "Fixing accessibility",
  "tool_name": "ui_skills",
  "tool_args": {
    "action": "fixing_accessibility",
    "file_path": "./src/pages/Dashboard.vue"
  }
}
```

#### Fix motion performance
```
{
  "thoughts": ["I need to improve animation performance..."],
  "headline": "Fixing motion performance",
  "tool_name": "ui_skills",
  "tool_args": {
    "action": "fixing_motion",
    "file_path": "./src/components/Modal.vue"
  }
}
```

#### Add metadata/SEO
```
{
  "thoughts": ["I need to add SEO meta tags..."],
  "headline": "Adding metadata",
  "tool_name": "ui_skills",
  "tool_args": {
    "action": "fixing_metadata",
    "file_path": "./src/pages/Landing.vue"
  }
}
```

#### Get design guidance
```
{
  "thoughts": ["I need design direction for a new component..."],
  "headline": "Getting design guidance",
  "tool_name": "ui_skills",
  "tool_args": {
    "action": "frontend_design",
    "description": "A habit tracker with focus timer"
  }
}
```

#### Full polish workflow
```
{
  "thoughts": ["I need the complete polish workflow..."],
  "headline": "Getting full polish workflow",
  "tool_name": "ui_skills",
  "tool_args": {
    "action": "full_polish",
    "file_path": "./src/pages/App.vue"
  }
}
```

#### Notes
1. The tool analyzes code and provides actionable recommendations
2. Supports Vue, React, Svelte, and HTML files
3. Works with Tailwind CSS classes
4. Provides WCAG 2.1 accessibility guidelines
5. Includes prefers-reduced-motion best practices
6. Suggests proper meta tags for SEO

#### Recommended Workflow

For best results, run actions in this order:
1. `analyze` - Get overall scores and identify issues
2. `baseline_ui` - Fix spacing, typography, states
3. `fixing_accessibility` - Add ARIA, labels, keyboard nav
4. `fixing_motion` - Add reduced-motion support
5. `fixing_metadata` - Add SEO tags (for pages)

#### What Each Action Checks

**baseline_ui:**
- Consistent spacing scale
- Typography hierarchy
- Hover states
- Focus states
- Disabled states
- Dark mode support
- Responsive breakpoints

**fixing_accessibility:**
- Image alt text
- Button labels
- Input labels
- ARIA attributes
- Heading hierarchy
- Keyboard navigation
- Lang attribute

**fixing_motion:**
- prefers-reduced-motion support
- Layout-triggering animations
- Animation duration
- Transform/opacity usage
- will-change property

**fixing_metadata:**
- Title tag
- Meta description
- Open Graph tags
- Twitter cards
- Canonical URL
- Viewport meta
- Charset
