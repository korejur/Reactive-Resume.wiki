# [Enhancement] Show Popover on Hover for Resume Cards in Dashboard #2216

## Issue
The dashboard's resume cards currently require a click to display their popover details, creating unnecessary friction for users seeking quick information previews without committing to an action. By implementing hover-triggered popovers for resume cards, users will benefit from instant previews while retaining click functionality for deeper interactions such as opening the full editor.

## Requirements
To ensure optimal user experience, the popover should appear after a 300ms hover delay, preventing accidental triggers during normal cursor movement across the interface. Smooth CSS transitions should be integrated for appear/disappear animations, creating a refined and professional feel. When the cursor leaves the card, a 200ms closing delay should be applied to prevent disruptive flickering caused by minor cursor movements. Since hover functionality isn't available on mobile devices, a mobile-responsive fallback with tap-to-show behavior must be incorporated. The popover should be carefully positioned relative to its parent card without overlapping any critical UI elements, thereby maintaining the interface's clarity and overall usability.

![Dropdown Menu](https://github.com/korejur/Reactive-Resume/blob/1353111158cd7c620f988a67beb72259121e834c/images/dropdown.png)

## Source code files
The source file modified on this issue is *src/pages/dashboard/resumes/_layouts/grid/_components/resume-card.tsx*

## Fix source code
#### Changes in resume-card.tsx
```
const [isTouchDevice, setIsTouchDevice] = useState(false);
   const [isOpen, setIsOpen] = useState(false);
   const cardRef = useRef<HTMLDivElement>(null);
   const timerRef = useRef<NodeJS.Timeout | null>(null);
 
   useEffect(() => {
     const checkTouch = () => {
       return (
         "ontouchstart" in window ||
         navigator.maxTouchPoints > 0 ||
         // eslint-disable-next-line lingui/no-unlocalized-strings
         window.matchMedia(`(pointer: coarse)`).matches
       );
     };
 
     setIsTouchDevice(checkTouch());
 
      const handleScroll = () => {
       if (isTouchDevice && isOpen) {
         setIsOpen(false);
       }
     };
 
     window.addEventListener("scroll", handleScroll, { passive: true });
 
     return () => {
       if (timerRef.current) clearTimeout(timerRef.current);
       window.removeEventListener("scroll", handleScroll);
     };
   }, []);
   }, [isTouchDevice, isOpen]);
 
   const handleMouseEnter = () => {
     if (isTouchDevice) return;
 
     if (timerRef.current) clearTimeout(timerRef.current);
 
     timerRef.current = setTimeout(() => {
       setIsOpen(true);
     }, 300);
   };
 
   const handleMouseLeave = () => {
     if (isTouchDevice) return;
 
     if (timerRef.current) {
       clearTimeout(timerRef.current);
       timerRef.current = null;
     }
 
     timerRef.current = setTimeout(() => {
      setIsOpen(false);
    }, 200);
   };
 
   const handleCardClick = (e: React.MouseEvent) => {
     if (!isTouchDevice) return;
 
     e.stopPropagation();
 
     setIsOpen((prev) => !prev);
   };
 
   const handleOpenChange = (open: boolean) => {
     if (isTouchDevice) {
       if (!open) {
         setIsOpen(false);
       }
     } else {
       setIsOpen(open);
     }
   };

   // Code continues (...)

    <div
       ref={cardRef}
       className="relative"
       onMouseEnter={handleMouseEnter}
       onMouseLeave={handleMouseLeave}
     >
        <DropdownMenu open={isOpen} modal={false} onOpenChange={handleOpenChange}>
         <DropdownMenuTrigger
           className="w-full text-left"
           data-state={isOpen ? "open" : "closed"}
           aria-expanded={isOpen}
           onClick={handleCardClick}
         >
         // Code continues (...)
         </DropdownMenuTrigger>
            <DropdownMenuPortal>
                <DropdownMenuContent
                    sideOffset={5}
                    align="start"
                    onMouseEnter={handleMouseEnter}
                    onMouseLeave={handleMouseLeave}
                    onClick={(e) => {
                    isTouchDevice && e.stopPropagation();
                    }}
                >
                // Code continues (...)
                </DropdownMenuContent>
             </DropdownMenuPortal>
        </DropdownMenu>
   </div>
   ```

   ## Design of the fix

While developing a solution for the hover-triggered popovers, careful consideration was given to address all requirements specified in the issue description. The implementation approach focused on creating a seamless user experience across both desktop and mobile devices with appropriate timing delays and smooth transitions.

![Use Case Diagram](https://github.com/korejur/Reactive-Resume/blob/1353111158cd7c620f988a67beb72259121e834c/images/usecase.png)

The core of the fix involved restructuring the resume card component to properly handle hover states with appropriate timing. A timeout-based approach was implemented using `useRef` and `setTimeout` to ensure the popover appears after a 300ms hover delay, preventing accidental triggering during normal cursor movement, and disappears after 200ms. To maintain a smooth experience and prevent flickering, mouse enter and leave events were carefully managed with appropriate handlers (`handleMouseEnter` and `handleMouseLeave`) that control the dropdown's visibility state.

For optimal positioning, the implementation incorporated `DropdownMenuPortal` which renders the popover content at the document root level, preventing layout issues and ensuring the popover appears correctly relative to its parent card without overlapping other UI elements. The `sideOffset` and `align` properties were used to fine-tune the popover's position for optimal visibility.

Mobile responsiveness was achieved by detecting touch devices through feature detection in the `useEffect` hook. For touch interfaces, the hover behavior was replaced with a tap-to-show interaction pattern through the `handleCardClick` function. An additional scroll detection mechanism was implemented that automatically closes the popover when scrolling is detected on mobile devices, providing a more intuitive experience. The `modal={false}` setting ensures that the dropdown doesn't prevent interaction with other elements on the page, maintaining accessibility throughout the interface.

By utilizing Radix UI's dropdown primitives with carefully structured event handlers and state management, the implementation successfully meets all the requirements while providing a polished, accessible user experience across different devices and interaction modes.

## Submit the fix
The pull request is submitted on Github and can be found at:
[Reactive-Resume Pull Request #2280](https://github.com/AmruthPillai/Reactive-Resume/pull/2280) and the issue can be found at [Issue #2216](https://github.com/AmruthPillai/Reactive-Resume/issues/2216).