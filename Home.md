# RIVE
## hvilken teknologi bygger systemet på
### Kompakt .riv format (og .rml til CLI). Egen Rive Renderer / GPU Canvas (vektor, raster, 3D via WebGL2/WGSL-shaders). Logik skrives i AnimaScript (TypeScript-syntaks), der kompileres til WebAssembly i en sandbox. MIT-licenserede runtimes.
## hvordan implementeres det i DOMén
### Placeres i DOM'en som ét enkelt komponent drevet af WebGL2/GPU Canvas.
## er der et API eller Library der kan hjælpe impementation
### Open-source runtimes, Rive CLI samt AnimaScript API
## hvilke muligheder er der for implementation
### Web (JS, React), mobil (iOS, Android), desktop (macOS, Windows, Linux), frameworks (Flutter, React Native), spilmotorer (Rive, Unity, Unreal), konsoller (PS5, Xbox, Switch), no-code (Framer, Webflow, Wix Studio), bilskærme og smart-TV/Apple TV
## hvilke hosting muligheder er der i forbindelse med systemet
### .riv og .rml filer gemmes i Git/Perforce og hostes på egne webservere uden royalty-gebyrer, med option for cloud-sync via Rive-konto

# SPLINE
## hvilken teknologi bygger systemet på
### Realtids-3D i browseren via WebGPU og WebGL på web, samt native renderere på mobil (Apple Metal på iOS og Android Vulkan på Android). AI-integration via Spline MCP.
## hvordan implementeres det i DOMén
### Indlejres via en viewer (embed), offentlig URL eller ved eksport af kildekode (f.eks. React-komponenter)
## er der et API eller Library der kan hjælpe impementation
### npm-pakken @splinetool/runtime, native views (SwiftUI til iOS/Xcode, Jetpack Compose til Android) samt Spline MCP.
## hvilke muligheder er der for implementation
### Web (embed/link/React-eksport), mobil (native iOS/Android, APK/App Bundle) og CMS-platforme som Webflow.
## hvilke hosting muligheder er der i forbindelse med systemet
### Tre muligheder: Spline-hosting (direkte link/viewer), Indlejret visning (embed) på eget site eller Egen hosting via eksporteret kildekode.

# LOTTIEFILES
## hvilken teknologi bygger systemet på
### LottieFiles bygger på åbne standarder og formater som Lottie JSON og dotLottie (.lottie). Det er opbygget med TypeScript-first API'er og er udgivet under en open-source MIT-licens uden vendor lock-in.
## hvordan implementeres det i DOMén
### På websider afspilles animationerne ved hjælp af dotLottie runtimes.
## er der et API eller Library der kan hjælpe impementation
### Ja, der findes dotLottie runtimes til web og mobil, et Creator API samt et Docs API (OpenAPI).
## hvilke muligheder er der for implementation
### Det kan bruges i både web og mobilapplikationer samt på tværs af adskillige frameworks og platforme.
## hvilke hosting muligheder er der i forbindelse med systemet
### Da formaterne er åbne specifikationer og udgivet under MIT-licensen, kan du enten hoste filerne selv (f.eks. på din egen server/CDN) eller benytte LottieFiles egne værktøjer