# Personal portfolio

# Personal Portfolio Landing Page Design

## Overview

A modern, responsive, and minimalist personal portfolio landing page built with pure HTML5, CSS3, and vanilla JavaScript. The application will showcase professional skills, projects, and personal information through a clean, intuitive interface with subtle animations and elegant typography.

**Repository Name:** `personal-portfolio`

**Key Features:**

- Modern minimalist design with professional aesthetics
- Fully responsive layout for all devices
- Smooth scroll animations and hover effects
- Dark/light theme support
- Social media integration
- Project showcase with interactive grid
- Professional typography using Inter/Poppins fonts
- Pure vanilla JavaScript (no frameworks)

## Technology Stack & Dependencies

**Core Technologies:**

- HTML5 (Semantic markup)
- CSS3 (Modern features, Grid, Flexbox, Custom Properties)
- Vanilla JavaScript (ES6+)

**Styling & Animation:**

- CSS3 with custom properties for theming
- CSS Animations and Transitions
- AOS (Animate On Scroll) library via CDN
- Inter/Poppins fonts from Google Fonts

**Build & Development:**

- Live Server for development
- No build process required
- Direct deployment to any static hosting
- Git for version control

## Component Architecture

### File Structure

```
personal-portfolio/
├── index.html
├── css/
│   ├── styles.css
│   ├── components.css
│   ├── animations.css
│   └── responsive.css
├── js/
│   ├── main.js
│   ├── theme.js
│   ├── skills.js
│   ├── projects.js
│   └── animations.js
├── assets/
│   ├── images/
│   ├── icons/
│   └── projects/
├── data/
│   ├── skills.json
│   └── projects.json
└── README.md
```

### Component Definition

```mermaid
graph TD
    A[index.html] --> B[Header Section]
    A --> C[Hero Section]
    A --> D[About Section]
    A --> E[Skills Section]
    A --> F[Projects Section]
    A --> G[Footer Section]

    E --> H[Skill Cards]
    F --> I[Project Cards]
    G --> J[Social Links]
```

### HTML Structure

**1. Header Section**

- Navigation bar with smooth scroll links
- Theme toggle button
- Mobile hamburger menu
- Sticky header behavior

**2. Hero Section**

- Personal introduction area
- Animated name and title display
- Call-to-action buttons
- Background gradient animation

**3. About Section**

- Personal description and summary
- Professional background
- Fade-in animations on scroll

**4. Skills Section**

- Hard skills showcase (Java, C#, Angular, SQL)
- Interactive skill cards with proficiency levels
- Technology icons and descriptions
- Progress bars for skill proficiency
- Category filtering

**5. Projects Section**

- Project grid layout
- Filter and sort functionality
- Project card hover effects
- Modal for project details

**6. Footer Section**

- Contact information
- Social media links
- Copyright and attribution

### JavaScript Modules

**1. main.js (Core Application)**

```javascript
// Main application initialization
class PortfolioApp {
  constructor() {
    this.activeSection = "hero";
    this.isLoading = false;
    this.init();
  }

  init() {
    this.setupEventListeners();
    this.initializeAnimations();
    this.loadData();
  }

  setupEventListeners() {
    // Scroll event for active section detection
    window.addEventListener("scroll", this.handleScroll.bind(this));

    // Theme toggle
    document
      .getElementById("theme-toggle")
      .addEventListener("click", () => this.themeManager.toggleTheme());

    // Mobile menu toggle
    document
      .getElementById("mobile-menu-btn")
      .addEventListener("click", this.toggleMobileMenu.bind(this));
  }
}
```

**2. theme.js (Theme Management)**

```javascript
class ThemeManager {
  constructor() {
    this.currentTheme = localStorage.getItem("portfolio-theme") || "light";
    this.applyTheme(this.currentTheme);
  }

  toggleTheme() {
    this.currentTheme = this.currentTheme === "light" ? "dark" : "light";
    this.applyTheme(this.currentTheme);
    localStorage.setItem("portfolio-theme", this.currentTheme);
  }

  applyTheme(theme) {
    document.documentElement.setAttribute("data-theme", theme);
    this.updateThemeIcon(theme);
  }
}
```

**3. skills.js (Skills Management)**

```javascript
class SkillsManager {
  constructor() {
    this.skills = [];
    this.selectedCategory = "all";
    this.loadSkills();
  }

  async loadSkills() {
    try {
      const response = await fetch("./data/skills.json");
      this.skills = await response.json();
      this.renderSkills();
      this.animateProgressBars();
    } catch (error) {
      console.error("Error loading skills:", error);
      this.loadFallbackSkills();
    }
  }

  filterSkills(category) {
    this.selectedCategory = category;
    this.renderSkills();
  }
}
```

**4. projects.js (Projects Management)**

```javascript
class ProjectsManager {
  constructor() {
    this.projects = [];
    this.filteredProjects = [];
    this.selectedCategory = "all";
    this.loadProjects();
  }

  async loadProjects() {
    try {
      const response = await fetch("./data/projects.json");
      this.projects = await response.json();
      this.filteredProjects = this.projects;
      this.renderProjects();
    } catch (error) {
      console.error("Error loading projects:", error);
    }
  }
}
```

### Data Structure

**skills.json:**

```json
[
  {
    "id": "1",
    "name": "Java",
    "category": "programming",
    "proficiency": 85,
    "yearsExperience": 4,
    "icon": "assets/icons/java.svg",
    "color": "#f89820",
    "description": "Enterprise applications, Spring Boot, microservices architecture",
    "projects": ["E-commerce Backend", "Banking System", "Inventory Management"]
  },
  {
    "id": "2",
    "name": "C#",
    "category": "programming",
    "proficiency": 80,
    "yearsExperience": 3,
    "icon": "assets/icons/csharp.svg",
    "color": "#239120",
    "description": ".NET applications, ASP.NET Core, desktop applications",
    "projects": ["CRM System", "Data Analytics Tool", "Windows Service"]
  },
  {
    "id": "3",
    "name": "Angular",
    "category": "framework",
    "proficiency": 90,
    "yearsExperience": 3,
    "icon": "assets/icons/angular.svg",
    "color": "#dd1b16",
    "description": "Modern web applications, TypeScript, reactive programming",
    "projects": [
      "Portfolio Website",
      "Dashboard Application",
      "E-commerce Frontend"
    ]
  },
  {
    "id": "4",
    "name": "SQL",
    "category": "database",
    "proficiency": 75,
    "yearsExperience": 4,
    "icon": "assets/icons/sql.svg",
    "color": "#336791",
    "description": "Database design, query optimization, stored procedures",
    "projects": [
      "Data Warehouse",
      "Reporting System",
      "Performance Optimization"
    ]
  }
]
```

**projects.json:**

```json
[
  {
    "id": "1",
    "title": "E-commerce Platform",
    "description": "Modern e-commerce solution with responsive design",
    "technologies": ["HTML5", "CSS3", "JavaScript", "Node.js"],
    "imageUrl": "assets/projects/ecommerce.jpg",
    "githubUrl": "https://github.com/username/ecommerce",
    "liveUrl": "https://ecommerce-demo.com",
    "category": "fullstack"
  }
]
```

## Navigation & Routing

### Single Page Navigation

**HTML Structure:**

```html
<nav class="navbar">
  <div class="nav-container">
    <a href="#hero" class="nav-link" data-section="hero">Home</a>
    <a href="#about" class="nav-link" data-section="about">About</a>
    <a href="#skills" class="nav-link" data-section="skills">Skills</a>
    <a href="#projects" class="nav-link" data-section="projects">Projects</a>
    <a href="#contact" class="nav-link" data-section="contact">Contact</a>
  </div>
</nav>
```

**JavaScript Navigation:**

```javascript
class NavigationManager {
  constructor() {
    this.activeSection = "hero";
    this.setupSmoothScrolling();
    this.setupActiveSection();
  }

  setupSmoothScrolling() {
    document.querySelectorAll(".nav-link").forEach((link) => {
      link.addEventListener("click", (e) => {
        e.preventDefault();
        const targetId = link.getAttribute("href").substring(1);
        this.scrollToSection(targetId);
      });
    });
  }

  scrollToSection(sectionId) {
    const element = document.getElementById(sectionId);
    element.scrollIntoView({ behavior: "smooth" });
  }
}
```

**Navigation Features:**

- Smooth scroll to sections using native scrollIntoView
- Active section detection using Intersection Observer API
- Mobile hamburger menu with slide animations
- Back-to-top button with fade-in animation
- Hash-based URL updates for direct linking

## Styling Strategy

### Design System

**Color Palette:**

_Light Theme:_

```css
:root {
  --primary-color: #2563eb;
  --primary-hover: #1d4ed8;
  --secondary-color: #64748b;
  --background-primary: #ffffff;
  --background-secondary: #f8fafc;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --border-color: #e2e8f0;
  --shadow-color: rgba(0, 0, 0, 0.1);
}
```

_Dark Theme:_

```css
:root[data-theme="dark"] {
  --primary-color: #3b82f6;
  --primary-hover: #2563eb;
  --secondary-color: #94a3b8;
  --background-primary: #0f172a;
  --background-secondary: #1e293b;
  --text-primary: #f1f5f9;
  --text-secondary: #cbd5e1;
  --border-color: #334155;
  --shadow-color: rgba(0, 0, 0, 0.3);
}
```

**Typography Scale:**

```css
/* Primary Font: Inter */
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap");

/* Secondary Font: Poppins for headings */
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap");

:root {
  --font-primary: "Inter", sans-serif;
  --font-heading: "Poppins", sans-serif;

  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  --text-4xl: 2.25rem;
  --text-5xl: 3rem;
}
```

**Spacing System:**

```css
:root {
  --spacing-1: 0.25rem;
  --spacing-2: 0.5rem;
  --spacing-3: 0.75rem;
  --spacing-4: 1rem;
  --spacing-6: 1.5rem;
  --spacing-8: 2rem;
  --spacing-12: 3rem;
  --spacing-16: 4rem;
  --spacing-24: 6rem;
}
```

### CSS Architecture

**BEM Methodology:**

```css
/* Component-specific styles */
.portfolio-hero {
  &__container {
  }
  &__content {
  }
  &__title {
  }
  &__subtitle {
  }
  &__cta {
  }
}

.portfolio-skills {
  &__container {
  }
  &__grid {
  }
  &__card {
  }
  &__progress {
  }
  &__filter {
  }
}

.portfolio-projects {
  &__grid {
  }
  &__card {
  }
  &__filter {
  }
}
```

**Responsive Breakpoints:**

```css
:root {
  --breakpoint-sm: 640px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 1024px;
  --breakpoint-xl: 1280px;
}
```

### Animation Strategy

**Scroll Animations (AOS):**

```typescript
// Configuration
AOS.init({
  duration: 800,
  easing: "ease-in-out-cubic",
  once: true,
  offset: 100,
});
```

**Hover Effects:**

```css
.skill-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);

  &:hover {
    transform: translateY(-4px) scale(1.02);
    box-shadow: 0 15px 30px -5px var(--shadow-color);

    .skill-card__progress {
      animation: progressPulse 0.6s ease-in-out;
    }
  }
}

.project-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);

  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 25px -5px var(--shadow-color);
  }
}
```

**CSS Animations:**

```css
/* Fade in animation */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Skill progress animation */
@keyframes skillProgress {
  from {
    width: 0%;
  }
  to {
    width: var(--target-width);
  }
}

/* Progress pulse animation */
@keyframes progressPulse {
  0%,
  100% {
    transform: scaleY(1);
  }
  50% {
    transform: scaleY(1.1);
  }
}

/* Typing animation for hero text */
@keyframes typing {
  from {
    width: 0;
  }
  to {
    width: 100%;
  }
}

@keyframes blink {
  50% {
    border-color: transparent;
  }
}

.fade-in {
  animation: fadeIn 0.6s ease-out;
}

.skill-progress {
  animation: skillProgress 1.2s ease-out;
}

.typing-text {
  overflow: hidden;
  border-right: 2px solid var(--primary-color);
  white-space: nowrap;
  animation: typing 3s steps(40, end), blink 0.75s step-end infinite;
}
```

## Data Management

### Local Storage

**Theme Management:**

```javascript
class ThemeManager {
  constructor() {
    this.currentTheme = localStorage.getItem("portfolio-theme") || "light";
    this.applyTheme(this.currentTheme);
  }

  toggleTheme() {
    this.currentTheme = this.currentTheme === "light" ? "dark" : "light";
    this.applyTheme(this.currentTheme);
    localStorage.setItem("portfolio-theme", this.currentTheme);
  }

  applyTheme(theme) {
    document.documentElement.setAttribute("data-theme", theme);
    this.updateThemeIcon(theme);
  }
}
```

**Skills Data Management:**

```javascript
class SkillsManager {
  constructor() {
    this.skills = [
      {
        id: "1",
        name: "Java",
        category: "programming",
        proficiency: 85,
        yearsExperience: 4,
        icon: "assets/icons/java.svg",
        color: "#f89820",
        description:
          "Enterprise applications, Spring Boot, microservices architecture",
        projects: [
          "E-commerce Backend",
          "Banking System",
          "Inventory Management",
        ],
      },
      {
        id: "2",
        name: "C#",
        category: "programming",
        proficiency: 80,
        yearsExperience: 3,
        icon: "assets/icons/csharp.svg",
        color: "#239120",
        description: ".NET applications, ASP.NET Core, desktop applications",
        projects: ["CRM System", "Data Analytics Tool", "Windows Service"],
      },
      {
        id: "3",
        name: "Angular",
        category: "framework",
        proficiency: 90,
        yearsExperience: 3,
        icon: "assets/icons/angular.svg",
        color: "#dd1b16",
        description:
          "Modern web applications, TypeScript, reactive programming",
        projects: [
          "Portfolio Website",
          "Dashboard Application",
          "E-commerce Frontend",
        ],
      },
      {
        id: "4",
        name: "SQL",
        category: "database",
        proficiency: 75,
        yearsExperience: 4,
        icon: "assets/icons/sql.svg",
        color: "#336791",
        description: "Database design, query optimization, stored procedures",
        projects: [
          "Data Warehouse",
          "Reporting System",
          "Performance Optimization",
        ],
      },
    ];
  }

  getSkills() {
    return this.skills;
  }

  getSkillsByCategory(category) {
    return category === "all"
      ? this.skills
      : this.skills.filter((skill) => skill.category === category);
  }

  getSkillProficiencyAverage() {
    const total = this.skills.reduce(
      (sum, skill) => sum + skill.proficiency,
      0
    );
    return Math.round(total / this.skills.length);
  }
}
```

**Project Data Management:**

```javascript
class ProjectsManager {
  constructor() {
    this.projects = [
      {
        id: "1",
        title: "E-commerce Platform",
        description: "Modern e-commerce solution with responsive design",
        technologies: ["HTML5", "CSS3", "JavaScript", "Node.js"],
        imageUrl: "assets/projects/ecommerce.jpg",
        githubUrl: "https://github.com/username/ecommerce",
        liveUrl: "https://ecommerce-demo.com",
        category: "fullstack",
      },
      // More projects...
    ];
  }

  getProjects() {
    return this.projects;
  }

  getProjectsByCategory(category) {
    return category === "all"
      ? this.projects
      : this.projects.filter((project) => project.category === category);
  }
}
```

### Event Handling

**Scroll Position Tracking:**

```javascript
class ScrollManager {
  constructor() {
    this.activeSection = "hero";
    this.sections = ["hero", "about", "skills", "projects", "contact"];
    this.setupScrollTracking();
  }

  setupScrollTracking() {
    // Throttled scroll event handler
    let ticking = false;

    window.addEventListener("scroll", () => {
      if (!ticking) {
        requestAnimationFrame(() => {
          this.updateActiveSection();
          ticking = false;
        });
        ticking = true;
      }
    });

    // Intersection Observer for better performance
    this.setupIntersectionObserver();
  }

  setupIntersectionObserver() {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            this.setActiveSection(entry.target.id);
          }
        });
      },
      {
        threshold: 0.5,
      }
    );

    this.sections.forEach((sectionId) => {
      const element = document.getElementById(sectionId);
      if (element) observer.observe(element);
    });
  }

  setActiveSection(sectionId) {
    this.activeSection = sectionId;
    this.updateNavigationState();
  }
}
```

**Skills Component Logic:**

```javascript
class SkillsComponent {
  constructor() {
    this.skillsManager = new SkillsManager();
    this.selectedCategory = "all";
    this.animationInProgress = false;
  }

  init() {
    this.renderSkills();
    this.setupCategoryFilter();
    this.animateProgressBars();
  }

  setupCategoryFilter() {
    document.querySelectorAll(".skill-filter-btn").forEach((btn) => {
      btn.addEventListener("click", (e) => {
        const category = e.target.dataset.category;
        this.filterSkills(category);
      });
    });
  }

  filterSkills(category) {
    this.selectedCategory = category;
    this.renderSkills();
    this.animateProgressBars();
  }

  animateProgressBars() {
    const progressBars = document.querySelectorAll(".skill-progress-bar");

    progressBars.forEach((bar, index) => {
      setTimeout(() => {
        const proficiency = bar.dataset.proficiency;
        bar.style.width = `${proficiency}%`;
      }, index * 200);
    });
  }
}
```

## API Integration

### Form Handling

**Contact Form:**

```javascript
class ContactForm {
  constructor() {
    this.form = document.getElementById("contact-form");
    this.setupFormValidation();
    this.setupFormSubmission();
  }

  setupFormSubmission() {
    this.form.addEventListener("submit", async (e) => {
      e.preventDefault();

      if (this.validateForm()) {
        try {
          const formData = new FormData(this.form);
          await this.submitForm(formData);
          this.showSuccessMessage();
        } catch (error) {
          this.showErrorMessage();
        }
      }
    });
  }

  async submitForm(formData) {
    const response = await fetch("/api/contact", {
      method: "POST",
      body: formData,
    });

    if (!response.ok) {
      throw new Error("Form submission failed");
    }

    return response.json();
  }
}
```

### Social Media Integration

**Social Links:**

```javascript
class SocialLinksComponent {
  constructor() {
    this.socialLinks = [
      {
        platform: "linkedin",
        url: "https://linkedin.com/in/username",
        icon: "fab fa-linkedin",
        label: "LinkedIn Profile",
      },
      {
        platform: "github",
        url: "https://github.com/username",
        icon: "fab fa-github",
        label: "GitHub Profile",
      },
      {
        platform: "instagram",
        url: "https://instagram.com/username",
        icon: "fab fa-instagram",
        label: "Instagram Profile",
      },
    ];
  }

  render() {
    const container = document.getElementById("social-links");

    container.innerHTML = this.socialLinks
      .map(
        (link) => `
      <a href="${link.url}" 
         target="_blank" 
         rel="noopener noreferrer"
         class="social-link"
         aria-label="${link.label}">
        <i class="${link.icon}"></i>
      </a>
    `
      )
      .join("");
  }
}
```

## Testing Strategy

### Manual Testing

**Browser Testing:**

- Cross-browser compatibility (Chrome, Firefox, Safari, Edge)
- Responsive design testing on different screen sizes
- Touch interaction testing on mobile devices
- Keyboard navigation accessibility

**Functional Testing:**

```javascript
// Test checklist for manual testing
const testChecklist = {
  navigation: {
    smoothScroll: "Test smooth scrolling between sections",
    activeSection: "Verify active section highlighting",
    mobileMenu: "Test mobile hamburger menu functionality",
  },
  theme: {
    toggle: "Test light/dark theme switching",
    persistence: "Verify theme persistence on page reload",
  },
  skills: {
    progressBars: "Test skill progress bar animations",
    filtering: "Test skill category filtering",
    hoverEffects: "Verify hover animations on skill cards",
  },
  projects: {
    gridLayout: "Test project grid responsiveness",
    filtering: "Test project category filtering",
    externalLinks: "Verify GitHub and live demo links",
  },
  forms: {
    validation: "Test contact form validation",
    submission: "Test form submission (if backend available)",
  },
};
```

### JavaScript Unit Testing

**Test Examples:**

```javascript
// theme.test.js
describe("ThemeManager", () => {
  let themeManager;

  beforeEach(() => {
    localStorage.clear();
    themeManager = new ThemeManager();
  });

  test("should initialize with light theme by default", () => {
    expect(themeManager.currentTheme).toBe("light");
  });

  test("should toggle theme correctly", () => {
    themeManager.toggleTheme();
    expect(themeManager.currentTheme).toBe("dark");

    themeManager.toggleTheme();
    expect(themeManager.currentTheme).toBe("light");
  });

  test("should persist theme in localStorage", () => {
    themeManager.toggleTheme();
    expect(localStorage.getItem("portfolio-theme")).toBe("dark");
  });
});

// skills.test.js
describe("SkillsManager", () => {
  let skillsManager;

  beforeEach(() => {
    skillsManager = new SkillsManager();
  });

  test("should filter skills by category", () => {
    const programmingSkills = skillsManager.getSkillsByCategory("programming");
    expect(programmingSkills.length).toBeGreaterThan(0);
    expect(
      programmingSkills.every((skill) => skill.category === "programming")
    ).toBe(true);
  });

  test("should calculate average proficiency correctly", () => {
    const average = skillsManager.getSkillProficiencyAverage();
    expect(average).toBeGreaterThan(0);
    expect(average).toBeLessThanOrEqual(100);
  });
});
```

### Browser Testing

**Playwright E2E Testing:**

```javascript
// portfolio.spec.js
const { test, expect } = require("@playwright/test");

test.describe("Portfolio Landing Page", () => {
  test.beforeEach(async ({ page }) => {
    await page.goto("/");
  });

  test("should display all main sections", async ({ page }) => {
    await expect(page.locator("#hero")).toBeVisible();
    await expect(page.locator("#about")).toBeVisible();
    await expect(page.locator("#skills")).toBeVisible();
    await expect(page.locator("#projects")).toBeVisible();
    await expect(page.locator("#contact")).toBeVisible();
  });

  test("should navigate smoothly to sections", async ({ page }) => {
    await page.click('a[href="#about"]');
    await expect(page.locator("#about")).toBeInViewport();
  });

  test("should filter skills correctly", async ({ page }) => {
    await page.click('[data-category="programming"]');
    const skillCards = page.locator(".skill-card");
    await expect(skillCards).toHaveCount(2); // Java and C#
  });

  test("should toggle theme", async ({ page }) => {
    await page.click("#theme-toggle");
    await expect(page.locator("html")).toHaveAttribute("data-theme", "dark");

    await page.click("#theme-toggle");
    await expect(page.locator("html")).toHaveAttribute("data-theme", "light");
  });

  test("should be responsive on mobile", async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });

    await expect(page.locator(".mobile-menu-btn")).toBeVisible();
    await page.click(".mobile-menu-btn");
    await expect(page.locator(".mobile-nav")).toBeVisible();
  });
});
```

### Performance & Accessibility Testing

**Lighthouse Testing:**

```javascript
// lighthouse.config.js
module.exports = {
  ci: {
    collect: {
      url: ["http://localhost:3000"],
      numberOfRuns: 3,
    },
    assert: {
      assertions: {
        "categories:performance": ["warn", { minScore: 0.9 }],
        "categories:accessibility": ["error", { minScore: 0.95 }],
        "categories:best-practices": ["warn", { minScore: 0.9 }],
        "categories:seo": ["warn", { minScore: 0.9 }],
      },
    },
  },
};
```

**Accessibility Testing:**

```javascript
// accessibility.test.js
const { injectAxe, checkA11y } = require("axe-playwright");

test.describe("Accessibility Tests", () => {
  test("should not have accessibility violations", async ({ page }) => {
    await page.goto("/");
    await injectAxe(page);
    await checkA11y(page);
  });

  test("should be keyboard navigable", async ({ page }) => {
    await page.goto("/");

    // Test tab navigation
    await page.keyboard.press("Tab");
    await expect(page.locator(":focus")).toBeVisible();

    // Test skip links
    await page.keyboard.press("Enter");
    await expect(page.locator("#main-content")).toBeFocused();
  });
});
```
