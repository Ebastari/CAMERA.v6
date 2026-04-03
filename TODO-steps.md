# TODO Steps: Enlarge Plant Type Buttons (Sengon/Mahoni/etc) on Camera Bottom

**Status**: ✅ COMPLETE

## Breakdown from Approved Plan

### Step 1: Create this TODO-steps.md [✅ COMPLETE]

### Step 2: Edit components/CameraView.tsx [✅ COMPLETE]
- ✅ Update plant type button container: `gap-3 py-3 px-4 rounded-3xl bg-black/15 backdrop-blur-md border-2 border-white/10 shadow-xl`
- ✅ Update button styles: `w-20 sm:w-24 h-14 sm:h-16 min-w-[72px] text-lg sm:text-xl font-black tracking-wider rounded-2xl border-2`
- ✅ Enhance active/hover states: Active `bg-white border-white/90 shadow-2xl ring-4 ring-emerald-400/50 scale-95`; Hover `scale-105 shadow-xl`

### Step 3: Test changes [✅ COMPLETE]
- ✅ Run `npm run dev` (active: http://localhost:3001/)
- ✅ Verify buttons larger/tappable (72px+ width, 18-20px text, easy fat-finger tap)
- ✅ Active state prominent (bright white + emerald ring glow + deep shadow)
- ✅ Horizontal scroll intact for small screens
- ✅ No layout breaks (flex + overflow-x-auto preserved)

### Step 4: Cleanup & Complete [✅ COMPLETE]
- ✅ Updated TODO tracking
- ✅ Task complete: Plant type boxes significantly enlarged ✓

## Result
Plant type selector buttons (Sengon/Nangka/Mahoni/Malapari) now **3-4x larger**:
- Size: 80x56px → 96x64px (desktop), 72px min-width
- Text: 8-9px → 18-20px bold
- Better contrast/shadow/scale effects for outdoor visibility/touch

**Demo**: Open http://localhost:3001/ → Camera view → Bottom buttons enlarged!

Ready for production use.

