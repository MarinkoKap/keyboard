# Virtual Piano - Specification

## 1. Project Overview
- **Project name**: Virtual Piano
- **Type**: Single-page interactive web application
- **Core functionality**: A fully playable piano with mouse/touch interaction, featuring realistic piano key visuals and audio synthesis
- **Target users**: Anyone wanting to play piano sounds in browser

## 2. UI/UX Specification

### Layout Structure
- Centered piano container on page
- 2 octaves of piano keys (C4 to B5) - 14 white keys, 10 black keys
- Each white key: 60px wide, 220px tall
- Each black key: 36px wide, 140px tall
- Horizontal layout with black keys positioned between white keys

### Visual Design
- **Background**: Dark gradient (#1a1a2e to #16213e) with subtle radial glow
- **White keys**: 
  - Default: Linear gradient (#f8f8f8 to #e8e8e8)
  - Hover: Slight brightness increase
  - Active: Pressed appearance with inset shadow
- **Black keys**: 
  - Default: Linear gradient (#2d2d2d to #1a1a1a)
  - Hover: Subtle highlight
  - Active: Pressed appearance
- **Key labels**: Note names displayed on white keys (C, D, E, F, G, A, B)
- **Font**: "Crimson Pro" for elegant piano feel
- **Effects**: Subtle box-shadow on keys, smooth transitions

### Components
- Piano container with decorative border
- White keys (14 total)
- Black keys (10 total)
- Optional: Volume slider control
- Optional: Sustain toggle

## 3. Functionality Specification

### Core Features
1. **Mouse click to play**: Click any key to produce sound
2. **Keyboard support**: Map computer keyboard to piano keys
   - Lower row (Z-M): White keys C4-B4
   - Upper row (A-K): Black keys
3. **Touch support**: Tap keys on mobile/tablet devices
4. **Audio synthesis**: Use Web Audio API for realistic piano tones
5. **Visual feedback**: Keys animate when pressed

### Keyboard Mapping
```
White keys: Z=C4, X=D4, C=E4, V=F4, B=G4, N=A4, M=B4
           ,=C5, .=D5

Black keys: S=C#4, D=D#4, G=F#4, H=G#4, J=A#4
           K=C#5, ;=D#5
```

### User Interactions
- Mouse down on key → play note, key animates down
- Mouse up → stop note (or decay based on sustain)
- Keyboard press → same as mouse down
- Keyboard release → same as mouse up

### Edge Cases
- Multiple simultaneous key presses supported
- Rapid key triggering handled smoothly
- Works on mobile devices with touch

## 4. Acceptance Criteria
- [ ] Piano displays with correct layout (2 octaves)
- [ ] Clicking white keys produces correct musical notes
- [ ] Clicking black keys produces correct sharps/flats
- [ ] Keys show visual feedback when pressed
- [ ] Keyboard mapping works as specified
- [ ] Audio plays without delay
- [ ] Responsive and works on mobile
- [ ] No console errors
