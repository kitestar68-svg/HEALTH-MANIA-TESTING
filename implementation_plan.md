# Implementation Plan - TitanFit Health & Strategy

Building a premium, high-performance web application for health supplements and workout strategies.

## 1. Design Vision
- **Theme**: Dark Mode with Electric Emerald and Deep Slate accents.
- **Vibe**: Professional, high-energy, and premium (Glassmorphism, smooth transitions).
- **Typography**: 'Outfit' or 'Inter' from Google Fonts.

## 2. Technical Stack
- **Framework**: Vite (Vanilla JS for maximum performance and control).
- **Styling**: Modern CSS (Flexbox/Grid, CSS Variables, Keyframe Animations).
- **Icons**: Lucide-style SVG icons for a clean look.

## 3. Features & Pages
### A. Supplements Showcase
- Product cards for Mass Gainer, Protein Powder, and Protein Bars.
- Dynamic hover effects showing nutritional highlights.

### B. Daily Workout Charts
- **Beginner**: Foundational movements, focus on form.
- **Intermediate**: Split routines, hypertrophy focus.
- **Pro**: Advanced techniques (dropsets, supersets), high volume.

### C. Goal-Specific Strategies (Male/Female)
- **Weight Loss**: High-intensity cardio + strength circuits.
- **Weight Gain**: Heavy lifting + progressive overload + caloric surplus guidance.

## 4. Development Steps
1. **Initialize**: Scaffold project using Vite.
2. **Global Styles**: Define colors, fonts, and animations in `style.css`.
3. **Component Architecture**:
    - `Navbar`: Sticky with glass effect.
    - `Hero`: High-impact visual with CTA.
    - `Supplements`: Grid layout with premium cards.
    - `WorkoutSelector`: Interactive tabs for Level/Goal/Gender.
4. **Interactivity**: JS for tab switching and smooth scrolling.
5. **Assets**: Generate premium-quality images for supplements and athletes.
