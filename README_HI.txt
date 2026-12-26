CIVIL QA/QC PRO – JARVIS Edition (Offline PWA starter)
========================================================
इस पैकेज में:
- JARVIS-inspired mobile dashboard
- Test register: local browser storage
- Cube strength और relative compaction calculators
- NCR/RFI quick log
- JSON backup/restore और CSV export
- Basic command routing
- Browser-supported speech input और device text-to-speech
- Service worker + manifest (PWA install/offline cache)

महत्वपूर्ण:
1) डेटा इसी browser/device में रहता है। Browser data clear या app uninstall करने से पहले JSON backup लें।
2) Voice recognition सभी browsers/devices में उपलब्ध नहीं है। Android Chrome में microphone permission दें।
3) IS Code list केवल reference names है, full standards या verified acceptance limits नहीं। Latest official edition और project specification देखें।
4) यह शुरुआती usable starter है, पूर्ण enterprise QA/QC system नहीं। RFI/NCR workflow, advanced material forms, PDF reports, attachments, encrypted backup और robust database अगली development stages हैं।
5) Installable PWA के लिए HTTPS hosting जरूरी है। ZIP को GitHub Pages जैसे free HTTPS hosting पर publish करना होगा; फिर Android Chrome में site खोलकर menu > Add to Home screen / Install app चुनें।
6) बिना HTTPS पर सीधे file खोलने से service worker/offline installation काम नहीं करेगा। सामान्य screen features local browser में चल सकते हैं, पर PWA install नहीं।

7) Version 3 clause locator:
   - हर Test Guide में IS Standard/Part और उपलब्ध verified clause locator दिखता है।
   - जहाँ exact subclause/table number भरोसेमंद रूप से verify नहीं हुआ, वहाँ स्पष्ट रूप से 'current BIS copy में verify करें' लिखा है।
   - App में IS standard का पूरा copyrighted text शामिल नहीं है; यह reference locator है।
   - Cube test: IS 516 (Part 1/Sec 1):2021 Clause 3.6 (Test Results) और 3.7 (Test Report) के locators जोड़े गए हैं।
