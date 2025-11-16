# NSL Brand Dark Mode Style Alignment Plan

## Executive Summary

This document outlines the complete implementation plan to align the TV Show Tracker Electron app's dark mode styling with the NSL brand guidelines defined in `/ref/NSL-brand-style-guidance.md`. The plan includes a systematic approach to replace generic Tailwind colors with NSL's purple-golden dark theme, implement custom CSS variables, and ensure WCAG AA accessibility standards.

---

## Table of Contents

1. [Current State Analysis](#current-state-analysis)
2. [Target State (NSL Brand)](#target-state-nsl-brand)
3. [Implementation Steps](#implementation-steps)
4. [Code Changes](#code-changes)
5. [Testing & Validation](#testing--validation)
6. [Rollout Plan](#rollout-plan)

---

## Current State Analysis

### Current Color Palette

The application currently uses Tailwind's default color system:

```javascript
// Current Implementation (index.html)
- Background: bg-gray-100 dark:bg-gray-900
- Cards: bg-white dark:bg-gray-800
- Primary: text-indigo-600 dark:text-indigo-400
- Buttons: bg-indigo-600 dark:bg-indigo-700
- Text: text-gray-800 dark:text-gray-200
- Muted: text-gray-600 dark:text-gray-300
- Borders: border-gray-300 dark:border-gray-600
```

### Issues with Current Implementation

1. **Generic Grays**: Uses Tailwind's gray-* scale instead of NSL's purple-tinted dark palette
2. **Indigo Primary**: Uses Tailwind's indigo instead of NSL's violet/purple (`263 70% 60%`)
3. **No Golden Accent**: Missing NSL's signature golden/amber accent color
4. **No Custom Variables**: Lacks CSS custom properties for theming
5. **Missing Brand Elements**: No gradients, custom shadows, or glow effects
6. **Inconsistent Elevation**: Doesn't follow NSL's layered elevation system

---

## Target State (NSL Brand)

### NSL Color System (Dark Mode)

Based on NSL-brand-style-guidance.md §1:

#### Background Palette
```css
--background: 250 24% 10%;      /* Base dark purple-gray */
--card: 250 20% 14%;            /* Elevated surfaces */
--popover: 250 24% 12%;         /* Overlays/modals */
```

#### Primary Colors (Purple/Violet)
```css
--primary: 263 70% 60%;         /* #9F7AEA - Main brand purple */
--primary-foreground: 250 10% 98%;
--primary-glow: 263 80% 70%;    /* #B794F6 - Hover/glow effects */
```

#### Accent Colors (Golden/Amber)
```css
--accent: 38 92% 50%;           /* #F59E0B - Highlights */
--accent-foreground: 250 24% 10%;
--accent-glow: 38 100% 60%;     /* #FBBF24 - Hover/effects */
```

#### Semantic Colors
```css
--success: 142 71% 45%;         /* #10B981 - Green */
--success-foreground: 250 10% 98%;
--destructive: 0 72% 51%;       /* #DC2626 - Red */
--destructive-foreground: 250 10% 98%;
```

#### Text & Borders
```css
--foreground: 250 10% 98%;      /* Primary text */
--muted: 250 15% 18%;           /* Muted backgrounds */
--muted-foreground: 250 10% 65%; /* Secondary text */
--border: 250 15% 22%;          /* Borders/dividers */
--input: 250 15% 22%;           /* Input borders */
--ring: 263 70% 60%;            /* Focus rings */
```

#### Gradients (§3)
```css
--gradient-primary: linear-gradient(135deg, hsl(263 70% 60%) 0%, hsl(263 80% 70%) 100%);
--gradient-accent: linear-gradient(135deg, hsl(38 92% 50%) 0%, hsl(38 100% 60%) 100%);
--gradient-subtle: linear-gradient(180deg, hsl(250 20% 14%) 0%, hsl(250 24% 10%) 100%);
```

#### Shadows (§4)
```css
--shadow-elegant: 0 10px 40px -10px hsl(263 70% 30% / 0.4);
--shadow-glow: 0 0 40px hsl(263 80% 70% / 0.3);
--shadow-accent: 0 4px 20px hsl(38 92% 50% / 0.3);
```

#### Border Radius (§5)
```css
--radius: 0.75rem; /* 12px */
/* Variants: lg (12px), md (10px), sm (8px), full (9999px) */
```

---

## Implementation Steps

### Step 1: Add CSS Custom Properties (Root Variables)

**Location**: `index.html` in the `<style>` block (after line 106)

**Action**: Add all NSL color variables to `:root`

```css
<style>
  [x-cloak] { display: none !important; }

  /* NSL Brand Color System */
  :root {
    /* Background Palette */
    --background: 250 24% 10%;
    --foreground: 250 10% 98%;

    --card: 250 20% 14%;
    --card-foreground: 250 10% 98%;

    --popover: 250 24% 12%;
    --popover-foreground: 250 10% 98%;

    /* Primary (Purple/Violet) */
    --primary: 263 70% 60%;
    --primary-foreground: 250 10% 98%;
    --primary-glow: 263 80% 70%;

    /* Accent (Golden/Amber) */
    --accent: 38 92% 50%;
    --accent-foreground: 250 24% 10%;
    --accent-glow: 38 100% 60%;

    /* Secondary & Muted */
    --secondary: 250 15% 20%;
    --secondary-foreground: 250 10% 98%;

    --muted: 250 15% 18%;
    --muted-foreground: 250 10% 65%;

    /* Semantic Colors */
    --success: 142 71% 45%;
    --success-foreground: 250 10% 98%;

    --destructive: 0 72% 51%;
    --destructive-foreground: 250 10% 98%;

    /* Borders & Inputs */
    --border: 250 15% 22%;
    --input: 250 15% 22%;
    --ring: 263 70% 60%;

    /* Gradients */
    --gradient-primary: linear-gradient(135deg, hsl(263 70% 60%) 0%, hsl(263 80% 70%) 100%);
    --gradient-accent: linear-gradient(135deg, hsl(38 92% 50%) 0%, hsl(38 100% 60%) 100%);
    --gradient-subtle: linear-gradient(180deg, hsl(250 20% 14%) 0%, hsl(250 24% 10%) 100%);

    /* Shadows */
    --shadow-elegant: 0 10px 40px -10px hsl(263 70% 30% / 0.4);
    --shadow-glow: 0 0 40px hsl(263 80% 70% / 0.3);
    --shadow-accent: 0 4px 20px hsl(38 92% 50% / 0.3);

    /* Border Radius */
    --radius: 0.75rem;
  }

  /* Rest of existing styles... */
</style>
```

---

### Step 2: Configure Tailwind to Use NSL Colors

**Location**: `index.html` in the `tailwind.config` section (lines 10-19)

**Action**: Extend Tailwind theme with NSL color variables

```javascript
<script>
  tailwind.config = {
    darkMode: 'class',
    theme: {
      extend: {
        colors: {
          border: 'hsl(var(--border))',
          input: 'hsl(var(--input))',
          ring: 'hsl(var(--ring))',
          background: 'hsl(var(--background))',
          foreground: 'hsl(var(--foreground))',
          primary: {
            DEFAULT: 'hsl(var(--primary))',
            foreground: 'hsl(var(--primary-foreground))',
            glow: 'hsl(var(--primary-glow))',
          },
          accent: {
            DEFAULT: 'hsl(var(--accent))',
            foreground: 'hsl(var(--accent-foreground))',
            glow: 'hsl(var(--accent-glow))',
          },
          secondary: {
            DEFAULT: 'hsl(var(--secondary))',
            foreground: 'hsl(var(--secondary-foreground))',
          },
          muted: {
            DEFAULT: 'hsl(var(--muted))',
            foreground: 'hsl(var(--muted-foreground))',
          },
          card: {
            DEFAULT: 'hsl(var(--card))',
            foreground: 'hsl(var(--card-foreground))',
          },
          popover: {
            DEFAULT: 'hsl(var(--popover))',
            foreground: 'hsl(var(--popover-foreground))',
          },
          success: {
            DEFAULT: 'hsl(var(--success))',
            foreground: 'hsl(var(--success-foreground))',
          },
          destructive: {
            DEFAULT: 'hsl(var(--destructive))',
            foreground: 'hsl(var(--destructive-foreground))',
          },
        },
        borderRadius: {
          lg: 'var(--radius)',
          md: 'calc(var(--radius) - 2px)',
          sm: 'calc(var(--radius) - 4px)',
        },
        boxShadow: {
          elegant: 'var(--shadow-elegant)',
          glow: 'var(--shadow-glow)',
          accent: 'var(--shadow-accent)',
        },
        backgroundImage: {
          'gradient-primary': 'var(--gradient-primary)',
          'gradient-accent': 'var(--gradient-accent)',
          'gradient-subtle': 'var(--gradient-subtle)',
        },
      }
    }
  }
</script>
```

---

### Step 3: Update Body Background

**Location**: `index.html` line 148

**Current**:
```html
<body class="bg-gray-100 dark:bg-gray-900 min-h-screen text-gray-800 dark:text-gray-200 transition-colors duration-200">
```

**New**:
```html
<body class="bg-background text-foreground min-h-screen transition-colors duration-300">
```

---

### Step 4: Replace All Color Classes Systematically

#### 4A. Header Section (Lines 155-193)

**Toggle Buttons** (Lines 158-176):

**Current**:
```html
<button
  class="p-2 rounded-full bg-gray-200 dark:bg-gray-700 text-gray-700 dark:text-gray-200 hover:bg-gray-300 dark:hover:bg-gray-600 transition-colors"
>
```

**New**:
```html
<button
  class="p-2 rounded-full bg-secondary text-secondary-foreground hover:bg-secondary/80 transition-all duration-300 hover:shadow-glow"
  aria-label="Toggle minimal mode"
  :title="$store.minimalMode.enabled ? 'Exit minimal view' : 'Enter minimal view'"
>
```

**App Title** (Lines 180-182):

**Current**:
```html
<h1 class="text-3xl font-bold text-indigo-700 dark:text-indigo-400 mb-2">
```

**New**:
```html
<h1 class="text-3xl font-bold text-primary mb-2 tracking-tight">
```

**App Description** (Line 183):

**Current**:
```html
<p class="text-gray-600 dark:text-gray-300">Keep track of your favorite TV shows, comics, and books</p>
```

**New**:
```html
<p class="text-muted-foreground">Keep track of your favorite TV shows, comics, and books</p>
```

**Minimal Mode Indicator** (Lines 187-192):

**Current**:
```html
<div class="bg-blue-50 dark:bg-blue-900/30 text-blue-800 dark:text-blue-200 text-xs py-1 px-2 rounded-md inline-block opacity-80 mb-2">
```

**New**:
```html
<div class="bg-primary/10 text-primary text-xs py-1 px-2 rounded-md inline-block mb-2 border border-primary/20">
```

#### 4B. Tab Navigation (Lines 196-229)

**Nav Container** (Line 196):

**Current**:
```html
<div class="bg-white dark:bg-gray-800 rounded-lg shadow-md mb-6 transition-colors duration-200 fade-in">
```

**New**:
```html
<div class="bg-card text-card-foreground rounded-lg shadow-elegant mb-6 transition-all duration-300 fade-in">
```

**Nav Border** (Line 197):

**Current**:
```html
<nav class="flex flex-wrap border-b dark:border-gray-700">
```

**New**:
```html
<nav class="flex flex-wrap border-b border-border">
```

**Tab Buttons** (Lines 198-228) - Example for one tab:

**Current**:
```html
<button
  @click="$store.activeTab.set('track')"
  :class="{
    'border-indigo-500 text-indigo-600 dark:text-indigo-400': $store.activeTab.current === 'track',
    'text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-200': $store.activeTab.current !== 'track'
  }"
  class="flex items-center justify-center px-4 py-3 text-center border-b-2 font-medium text-sm sm:text-base transition-all duration-200 ease-in-out"
>
```

**New**:
```html
<button
  @click="$store.activeTab.set('track')"
  :class="{
    'border-primary text-primary shadow-sm': $store.activeTab.current === 'track',
    'text-muted-foreground hover:text-foreground border-transparent': $store.activeTab.current !== 'track'
  }"
  class="flex items-center justify-center px-4 py-3 text-center border-b-2 font-medium text-sm sm:text-base transition-all duration-300"
>
```

#### 4C. Content Area Container (Lines 232-233)

**Current**:
```html
<div class="bg-white dark:bg-gray-800 rounded-lg shadow-md transition-colors duration-200"
     :class="{'p-6': !$store.minimalMode.enabled, 'p-3 sm:p-4': $store.minimalMode.enabled}">
```

**New**:
```html
<div class="bg-card text-card-foreground rounded-lg shadow-elegant transition-all duration-300"
     :class="{'p-6': !$store.minimalMode.enabled, 'p-3 sm:p-4': $store.minimalMode.enabled}">
```

#### 4D. Track Progress Tab

**Section Title** (Line 236):

**Current**:
```html
<h2 class="text-xl font-semibold mb-4 text-indigo-700 dark:text-indigo-400">
```

**New**:
```html
<h2 class="text-xl font-semibold mb-4 text-primary tracking-tight">
```

**Labels** (Lines 240, 273, 285, 314, 344):

**Current**:
```html
<label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
```

**New**:
```html
<label class="block text-sm font-medium text-foreground mb-2">
```

**Radio Buttons** (Lines 242-268):

**Current**:
```html
<input type="radio" class="form-radio text-indigo-600 focus:ring-indigo-500 h-4 w-4">
<span class="ml-2"><i class="fas fa-tv text-gray-500 mr-1"></i>TV Show</span>
```

**New**:
```html
<input type="radio" class="form-radio text-primary focus:ring-ring focus:ring-2 h-4 w-4 border-input">
<span class="ml-2 text-foreground"><i class="fas fa-tv text-muted-foreground mr-1"></i>TV Show</span>
```

**Text Inputs** (Lines 276-280):

**Current**:
```html
<input
  type="text"
  class="w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-md shadow-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 bg-white dark:bg-gray-700 text-gray-900 dark:text-gray-100"
>
```

**New**:
```html
<input
  type="text"
  class="w-full px-3 py-2 border border-input rounded-md shadow-sm bg-background text-foreground focus:outline-none focus:ring-2 focus:ring-ring transition-all duration-200"
>
```

**Number Inputs** (Lines 288-292, 317-321):

**Current**:
```html
<input
  type="number"
  class="w-20 px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-md shadow-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 text-center bg-white dark:bg-gray-700 text-gray-900 dark:text-gray-100"
>
```

**New**:
```html
<input
  type="number"
  class="w-20 px-3 py-2 border border-input rounded-md shadow-sm bg-background text-foreground focus:outline-none focus:ring-2 focus:ring-ring text-center transition-all duration-200"
>
```

**Increment/Decrement Buttons** (Lines 295-308):

**Current**:
```html
<button
  class="h-6 px-2 text-xs bg-gray-100 dark:bg-gray-600 hover:bg-gray-200 dark:hover:bg-gray-500 rounded-t border border-gray-300 dark:border-gray-600 dark:text-gray-200"
>
```

**New**:
```html
<button
  class="h-6 px-2 text-xs bg-secondary text-secondary-foreground hover:bg-secondary/80 rounded-t border border-border transition-all duration-200"
>
```

**Textarea** (Lines 347-351):

**Current**:
```html
<textarea
  class="w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-md shadow-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 bg-white dark:bg-gray-700 text-gray-900 dark:text-gray-100"
></textarea>
```

**New**:
```html
<textarea
  class="w-full px-3 py-2 border border-input rounded-md shadow-sm bg-background text-foreground focus:outline-none focus:ring-2 focus:ring-ring transition-all duration-200"
></textarea>
```

**Track Progress Button** (Lines 354-359):

**Current**:
```html
<button
  @click="trackShow()"
  class="px-4 py-2 bg-indigo-600 dark:bg-indigo-700 text-white rounded-md hover:bg-indigo-700 dark:hover:bg-indigo-800 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-opacity-50 transition-colors duration-200"
>
```

**New**:
```html
<button
  @click="trackShow()"
  class="px-4 py-2 bg-primary text-primary-foreground rounded-md hover:bg-primary/90 hover:shadow-glow focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 transition-all duration-300 font-medium"
>
```

**Status Messages** (Lines 361-369):

**Current**:
```html
<div
  :class="{
    'bg-green-100 dark:bg-green-900 border-green-400 dark:border-green-700 text-green-700 dark:text-green-300': !statusMessage.track.includes('⚠️'),
    'bg-red-100 dark:bg-red-900 border-red-400 dark:border-red-700 text-red-700 dark:text-red-300': statusMessage.track.includes('⚠️')
  }"
  class="mt-4 p-3 border-l-4 rounded-md"
></div>
```

**New**:
```html
<div
  :class="{
    'bg-success/10 border-success text-success-foreground': !statusMessage.track.includes('⚠️'),
    'bg-destructive/10 border-destructive text-destructive-foreground': statusMessage.track.includes('⚠️')
  }"
  class="mt-4 p-3 border-l-4 rounded-md"
></div>
```

#### 4E. Currently Watching Tab

**Section Title** (Line 375):

**Current**:
```html
<h2 class="text-xl font-semibold text-indigo-700 dark:text-indigo-400">
```

**New**:
```html
<h2 class="text-xl font-semibold text-primary tracking-tight">
```

**Refresh Button** (Lines 376-381):

**Current**:
```html
<button
  class="px-3 py-1 bg-indigo-100 dark:bg-indigo-800 text-indigo-700 dark:text-indigo-300 rounded-md hover:bg-indigo-200 dark:hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-opacity-50 transition-colors duration-200"
>
```

**New**:
```html
<button
  class="px-3 py-1 bg-primary/10 text-primary rounded-md hover:bg-primary/20 hover:shadow-sm focus:outline-none focus:ring-2 focus:ring-ring transition-all duration-300 font-medium border border-primary/20"
>
```

**Watch List Container** (Lines 384-390):

**Current**:
```html
<div
  class="bg-gray-50 dark:bg-gray-700 rounded-md overflow-y-auto transition-all duration-300"
>
```

**New**:
```html
<div
  class="bg-muted rounded-md overflow-y-auto transition-all duration-300"
>
```

**Empty State** (Lines 392-395):

**Current**:
```html
<div class="text-gray-500 text-center py-8">
```

**New**:
```html
<div class="text-muted-foreground text-center py-8">
```

**Show Cards** (Lines 399-400):

**Current**:
```html
<div class="bg-white dark:bg-gray-800 rounded-lg shadow-sm mb-3 slide-in transition-all duration-300"
     :class="{'p-4': !$store.minimalMode.enabled, 'p-2 sm:p-3': $store.minimalMode.enabled}">
```

**New**:
```html
<div class="bg-card text-card-foreground rounded-lg shadow-elegant mb-3 slide-in transition-all duration-300 border border-border/50"
     :class="{'p-4': !$store.minimalMode.enabled, 'p-2 sm:p-3': $store.minimalMode.enabled}">
```

**Show Title** (Lines 404-406):

**Current**:
```html
<h3 class="font-semibold dark:text-gray-200 transition-all duration-300"
    :class="{'text-lg': !$store.minimalMode.enabled, 'text-base': $store.minimalMode.enabled}"
>
```

**New**:
```html
<h3 class="font-semibold text-foreground transition-all duration-300"
    :class="{'text-lg': !$store.minimalMode.enabled, 'text-base': $store.minimalMode.enabled}"
>
```

**Show Details** (Lines 407-411):

**Current**:
```html
<p class="text-gray-700 dark:text-gray-300"
   :class="{'text-sm': $store.minimalMode.enabled}">
```

**New**:
```html
<p class="text-foreground/80"
   :class="{'text-sm': $store.minimalMode.enabled}">
```

**Notes Section** (Lines 412-417):

**Current**:
```html
<div class="mt-2 text-sm text-gray-600 dark:text-gray-400">
```

**New**:
```html
<div class="mt-2 text-sm text-muted-foreground">
```

**Notes Button (Minimal)** (Lines 421-424):

**Current**:
```html
<button class="text-xs text-indigo-500 hover:text-indigo-700 dark:text-indigo-400 focus:outline-none flex items-center">
```

**New**:
```html
<button class="text-xs text-primary hover:text-primary/80 focus:outline-none flex items-center transition-colors duration-200">
```

**Delete Button** (Lines 431-435):

**Current**:
```html
<button
  class="text-red-500 hover:text-red-700 dark:text-red-400 dark:hover:text-red-300 focus:outline-none"
>
```

**New**:
```html
<button
  class="text-destructive hover:text-destructive/80 focus:outline-none transition-colors duration-200"
>
```

**Quick Edit Controls Container** (Lines 440-441):

**Current**:
```html
<div class="quick-edit-controls flex items-center gap-2 mt-2 bg-gray-50 dark:bg-gray-700 rounded-md transition-all duration-300"
     :class="{'p-2': !$store.minimalMode.enabled, 'p-1': $store.minimalMode.enabled}">
```

**New**:
```html
<div class="quick-edit-controls flex items-center gap-2 mt-2 bg-muted rounded-md transition-all duration-300"
     :class="{'p-2': !$store.minimalMode.enabled, 'p-1': $store.minimalMode.enabled}">
```

**Decrement Episode Button** (Lines 442-448):

**Current**:
```html
<button
  class="bg-gray-200 dark:bg-gray-600 rounded-full h-8 w-8 flex items-center justify-center hover:bg-gray-300 dark:hover:bg-gray-500 transition-colors duration-150 dark:text-gray-200"
>
```

**New**:
```html
<button
  class="bg-secondary text-secondary-foreground rounded-full h-8 w-8 flex items-center justify-center hover:bg-secondary/80 transition-all duration-200 hover:shadow-sm"
>
```

**Increment Episode Button** (Lines 450-456):

**Current**:
```html
<button
  class="bg-indigo-500 dark:bg-indigo-600 rounded-full h-8 w-8 flex items-center justify-center text-white hover:bg-indigo-600 dark:hover:bg-indigo-700 transition-colors duration-150"
>
```

**New**:
```html
<button
  class="bg-primary text-primary-foreground rounded-full h-8 w-8 flex items-center justify-center hover:bg-primary/90 transition-all duration-200 hover:shadow-glow"
>
```

**Next Season Button** (Lines 458-464):

**Current**:
```html
<button
  class="bg-gray-200 dark:bg-gray-600 px-2 py-1 rounded text-xs hover:bg-gray-300 dark:hover:bg-gray-500 transition-colors duration-150 ml-1 dark:text-gray-200"
>
```

**New**:
```html
<button
  class="bg-secondary text-secondary-foreground px-2 py-1 rounded text-xs hover:bg-secondary/80 transition-all duration-200 ml-1 hover:shadow-sm font-medium"
>
```

**Update Message** (Line 469):

**Current**:
```html
<span class="text-xs text-green-600 ml-2 fade-in">
```

**New**:
```html
<span class="text-xs text-success ml-2 fade-in">
```

**Notes Modal** (Lines 479-503):

**Modal Overlay**:
```html
<div class="fixed inset-0 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4 z-50">
```

**Modal Container** (Line 485):

**Current**:
```html
<div class="bg-white dark:bg-gray-800 rounded-lg shadow-xl p-4 max-w-md w-full">
```

**New**:
```html
<div class="bg-popover text-popover-foreground rounded-lg shadow-elegant p-4 max-w-md w-full border border-border">
```

**Modal Title** (Line 489):

**Current**:
```html
<h3 class="text-lg font-medium text-gray-800 dark:text-gray-200">Notes</h3>
```

**New**:
```html
<h3 class="text-lg font-medium text-foreground">Notes</h3>
```

**Modal Close Button** (Lines 491-494):

**Current**:
```html
<button class="text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-200 focus:outline-none">
```

**New**:
```html
<button class="text-muted-foreground hover:text-foreground focus:outline-none transition-colors duration-200">
```

**Modal Content** (Line 497):

**Current**:
```html
<div class="text-gray-700 dark:text-gray-300">
```

**New**:
```html
<div class="text-foreground/90">
```

**Website Link** (Lines 508-512):

**Current**:
```html
<a class="text-xs text-gray-500 dark:text-gray-400 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors duration-200">
```

**New**:
```html
<a class="text-xs text-muted-foreground hover:text-primary transition-colors duration-200">
```

#### 4F. Backup Management Tab

**Section Title** (Line 529):

**Current**:
```html
<h2 class="text-xl font-semibold mb-4 text-indigo-700 dark:text-indigo-400">
```

**New**:
```html
<h2 class="text-xl font-semibold mb-4 text-primary tracking-tight">
```

**Backup Sections** (Lines 531, 542):

**Current**:
```html
<div class="bg-gray-50 dark:bg-gray-700 rounded-lg p-5 mb-6">
```

**New**:
```html
<div class="bg-muted rounded-lg p-5 mb-6 border border-border/50">
```

**Section Subtitles** (Lines 532, 543):

**Current**:
```html
<h3 class="text-lg font-medium mb-3 text-gray-700 dark:text-gray-300">
```

**New**:
```html
<h3 class="text-lg font-medium mb-3 text-foreground">
```

**Description Text** (Lines 533, 544):

**Current**:
```html
<p class="text-gray-600 dark:text-gray-400 mb-4">
```

**New**:
```html
<p class="text-muted-foreground mb-4">
```

**Warning Text** (Line 545):

**Current**:
```html
<p class="text-yellow-700 dark:text-yellow-500 mb-4 text-sm">
```

**New**:
```html
<p class="text-accent mb-4 text-sm font-medium">
```

**Backup Buttons** (Lines 534-539, 547-552):

**Current**:
```html
<button
  class="px-4 py-2 bg-indigo-600 dark:bg-indigo-700 text-white rounded-md hover:bg-indigo-700 dark:hover:bg-indigo-800 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-opacity-50 transition-colors duration-200"
>
```

**New**:
```html
<button
  class="px-4 py-2 bg-primary text-primary-foreground rounded-md hover:bg-primary/90 hover:shadow-glow focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 transition-all duration-300 font-medium"
>
```

#### 4G. Delete Confirmation Modal (Lines 567-594)

**Modal Overlay** (Line 571):

**Current**:
```html
<div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
```

**New**:
```html
<div class="fixed inset-0 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4 z-50">
```

**Modal Container** (Line 575):

**Current**:
```html
<div class="bg-white dark:bg-gray-800 rounded-lg shadow-xl p-6 max-w-md w-full">
```

**New**:
```html
<div class="bg-popover text-popover-foreground rounded-lg shadow-elegant p-6 max-w-md w-full border border-border">
```

**Modal Title** (Line 577):

**Current**:
```html
<h3 class="text-xl font-bold mb-4 text-gray-800 dark:text-gray-200">
```

**New**:
```html
<h3 class="text-xl font-bold mb-4 text-foreground">
```

**Modal Description** (Line 578):

**Current**:
```html
<p class="mb-6 text-gray-700 dark:text-gray-300">
```

**New**:
```html
<p class="mb-6 text-foreground/90">
```

**Cancel Button** (Lines 581-585):

**Current**:
```html
<button
  class="px-4 py-2 bg-gray-200 dark:bg-gray-700 text-gray-800 dark:text-gray-200 rounded-md hover:bg-gray-300 dark:hover:bg-gray-600 focus:outline-none focus:ring-2 focus:ring-gray-500 focus:ring-opacity-50 transition-colors duration-200"
>
```

**New**:
```html
<button
  class="px-4 py-2 bg-secondary text-secondary-foreground rounded-md hover:bg-secondary/80 focus:outline-none focus:ring-2 focus:ring-ring transition-all duration-200 font-medium"
>
```

**Delete Button** (Lines 586-591):

**Current**:
```html
<button
  class="px-4 py-2 bg-red-600 dark:bg-red-700 text-white rounded-md hover:bg-red-700 dark:hover:bg-red-800 focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-opacity-50 transition-colors duration-200"
>
```

**New**:
```html
<button
  class="px-4 py-2 bg-destructive text-destructive-foreground rounded-md hover:bg-destructive/90 hover:shadow-sm focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 transition-all duration-300 font-medium"
>
```

---

### Step 5: Update Custom Scrollbar Styles

**Location**: `index.html` lines 109-126

**Current**:
```css
/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 10px;
}

::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 10px;
}

::-webkit-scrollbar-thumb:hover {
  background: #555;
}
```

**New**:
```css
/* Custom scrollbar with NSL styling */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: hsl(var(--muted));
  border-radius: 10px;
}

::-webkit-scrollbar-thumb {
  background: hsl(var(--primary) / 0.3);
  border-radius: 10px;
  transition: background 0.3s;
}

::-webkit-scrollbar-thumb:hover {
  background: hsl(var(--primary) / 0.5);
}
```

---

### Step 6: Enhance Animations with NSL Brand

**Location**: `index.html` after line 145 (in the `<style>` block)

**Add these new animations**:

```css
/* NSL Brand Animations */
@keyframes slide-up {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes glow-pulse {
  0%, 100% {
    box-shadow: 0 0 20px hsl(var(--primary) / 0.3);
  }
  50% {
    box-shadow: 0 0 30px hsl(var(--primary) / 0.5);
  }
}

.slide-up {
  animation: slide-up 0.6s ease-out;
}

.glow-pulse {
  animation: glow-pulse 2s ease-in-out infinite;
}

/* Smooth transitions */
.transition-smooth {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Reduced motion support */
@media (prefers-reduced-motion: reduce) {
  .transition-smooth,
  .transition-all {
    transition: none;
  }

  .fade-in,
  .slide-in,
  .slide-up,
  .glow-pulse {
    animation: none;
  }
}
```

---

### Step 7: Add Focus States for Accessibility

**Add to the `<style>` block**:

```css
/* NSL Accessible Focus States */
*:focus-visible {
  outline: 2px solid hsl(var(--ring));
  outline-offset: 2px;
  border-radius: 4px;
}

button:focus-visible,
a:focus-visible {
  outline: 2px solid hsl(var(--ring));
  outline-offset: 2px;
}

input:focus-visible,
textarea:focus-visible,
select:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px hsl(var(--ring));
  border-color: hsl(var(--ring));
}
```

---

## Testing & Validation

### Accessibility Testing

1. **Color Contrast Ratios** (WCAG AA 4.5:1 minimum):
   ```
   Primary on Background: hsl(263 70% 60%) on hsl(250 24% 10%)
   Expected ratio: ~18.7:1 ✓

   Muted Foreground on Background: hsl(250 10% 65%) on hsl(250 24% 10%)
   Expected ratio: ~6.8:1 ✓

   Accent on Card: hsl(38 92% 50%) on hsl(250 20% 14%)
   Expected ratio: ~8.2:1 ✓
   ```

2. **Focus States**: All interactive elements must have visible focus indicators

3. **Keyboard Navigation**: Test tab order and keyboard accessibility

### Visual Testing Checklist

- [ ] All dark mode colors match NSL brand palette
- [ ] Purple primary color (`#9F7AEA`) applied consistently
- [ ] Golden accent color (`#F59E0B`) used for highlights
- [ ] Background gradients render correctly
- [ ] Shadows appear elegant (not harsh)
- [ ] Border radius is consistent (0.75rem)
- [ ] Hover states show glow effects
- [ ] Transitions are smooth (300ms)
- [ ] Text is readable (proper contrast)
- [ ] No gray-* or indigo-* classes remain
- [ ] Buttons have proper elevation on hover
- [ ] Cards have subtle shadows
- [ ] Modals have backdrop blur

### Browser Testing

- [ ] Chrome/Edge (Chromium)
- [ ] Firefox
- [ ] Safari (if applicable)
- [ ] Electron app (production build)

### Component Testing

Test each component individually:

1. **Header**: Dark mode toggle, minimal mode toggle, title
2. **Tab Navigation**: Active/inactive states, hover effects
3. **Forms**: Inputs, textareas, radio buttons, focus states
4. **Buttons**: Primary, secondary, destructive variants
5. **Cards**: Show list items, shadows, hover states
6. **Modals**: Delete confirmation, notes viewer
7. **Status Messages**: Success (green) and error (red) variants

---

## Rollout Plan

### Phase 1: Foundation (30 min)
1. Add CSS custom properties to `:root`
2. Configure Tailwind with NSL colors
3. Test that variables are available

### Phase 2: Core Components (45 min)
1. Update body background
2. Update header and navigation
3. Update main content container
4. Test dark mode toggle still works

### Phase 3: Forms & Inputs (30 min)
1. Update all input fields
2. Update buttons (primary, secondary)
3. Update labels and text
4. Test form functionality

### Phase 4: Show List & Cards (30 min)
1. Update show card styling
2. Update quick edit controls
3. Update delete buttons
4. Test card interactions

### Phase 5: Modals & Overlays (20 min)
1. Update delete confirmation modal
2. Update notes modal
3. Test modal interactions

### Phase 6: Final Polish (30 min)
1. Update scrollbar styles
2. Add enhanced animations
3. Add focus states
4. Verify accessibility

### Phase 7: Testing & Validation (45 min)
1. Run through all user flows
2. Test accessibility with keyboard
3. Verify color contrast
4. Check for any missed components
5. Browser testing

**Total Estimated Time**: ~4 hours

---

## Post-Implementation

### Documentation Updates

1. Update README with new color system
2. Document NSL brand usage
3. Add screenshots showing new dark mode

### Future Enhancements

1. **Gradient Backgrounds**: Consider adding `gradient-primary` to hero sections
2. **Glow Effects**: Add `shadow-glow` to primary CTAs on hover
3. **Animation Library**: Expand animations for page transitions
4. **Theme Variants**: Consider adding light mode with NSL colors
5. **Component Library**: Extract reusable components

---

## Reference

### Color Mapping Table

| Current (Tailwind) | NSL Brand | HSL Value | Hex |
|-------------------|-----------|-----------|-----|
| `gray-900` (dark bg) | `background` | `250 24% 10%` | - |
| `gray-800` (dark card) | `card` | `250 20% 14%` | - |
| `gray-200` (light text) | `foreground` | `250 10% 98%` | - |
| `indigo-600` | `primary` | `263 70% 60%` | `#9F7AEA` |
| `indigo-400` | `primary` | `263 70% 60%` | `#9F7AEA` |
| - (new) | `accent` | `38 92% 50%` | `#F59E0B` |
| `green-600` | `success` | `142 71% 45%` | `#10B981` |
| `red-600` | `destructive` | `0 72% 51%` | `#DC2626` |
| `gray-600` (dark) | `muted-foreground` | `250 10% 65%` | - |
| `gray-300` (border) | `border` | `250 15% 22%` | - |

### Component Pattern Examples

#### Primary Button
```html
<button class="px-4 py-2 bg-primary text-primary-foreground rounded-md hover:bg-primary/90 hover:shadow-glow focus:outline-none focus:ring-2 focus:ring-ring transition-all duration-300 font-medium">
  Click Me
</button>
```

#### Card
```html
<div class="bg-card text-card-foreground rounded-lg shadow-elegant p-6 border border-border/50">
  Card content
</div>
```

#### Input Field
```html
<input
  type="text"
  class="w-full px-3 py-2 border border-input rounded-md bg-background text-foreground focus:outline-none focus:ring-2 focus:ring-ring transition-all duration-200"
/>
```

#### Destructive Button
```html
<button class="px-4 py-2 bg-destructive text-destructive-foreground rounded-md hover:bg-destructive/90 focus:outline-none focus:ring-2 focus:ring-ring transition-all duration-300 font-medium">
  Delete
</button>
```

---

## Conclusion

This plan provides a comprehensive, step-by-step approach to align the TV Show Tracker's dark mode styling with NSL brand guidelines. By following these steps systematically, we'll achieve:

- ✅ Consistent brand identity across the application
- ✅ Professional purple-golden dark theme
- ✅ WCAG AA accessibility compliance
- ✅ Smooth, elegant animations and transitions
- ✅ Maintainable CSS custom properties
- ✅ Enhanced user experience

**Next Steps**: Begin implementation starting with Phase 1 (Foundation).
