### Hi,


There is a custom snippet called group.liquid 
The current issue:

On mobile, the content boxes are displayed as 1 box per row. The client wants 2 boxes side by side per row on mobile.

A simple CSS change  does not solve the issue, because the layout seems to be controlled or overridden somewhere else in the theme, possibly by dynamic CSS generated from theme editor settings.

Your task:

1. Investigate how the group-content layout is built.
2. Find what is forcing the mobile layout to 1 box per row.
3. Check whether the value comes from:
   - section schema settings
   - block settings
   - dynamic {% style %} tags
   - inline styles
   - CSS variables
   - global theme CSS
   - JavaScript
4. Explain why a normal CSS override does not work.
5. Suggest the cleanest Shopify-friendly solution.
6. Apply the fix or show the exact code change.
7. Make sure the existing theme editor controls still work.
8. Make sure desktop layout is not broken.


Expected output:

- Root cause
- Files checked
- Explanation of the current layout logic
- Recommended fix
- Code diff or exact code changes
- Short debugging process
- ###
