# Profile feature inventory

| Feature | Status | Notes |
| --- | --- | --- |
| Terminal-inspired hero | Implemented | Local SVG, descriptive alt text and social links. |
| Introduction and experience | Implemented | Payment work is grounded in the public portfolio; learning interests are separate. |
| Technology radar | Implemented | Grouped by use; no proficiency levels are implied. |
| Selected projects | Implemented | Six original public repositories; stars are dynamic. |
| Analytics | Implemented, external | Stats, public language distribution and streak depend on third-party services; contribution activity links to GitHub's native graph. |
| Contribution snake | Configured, pending first run | The `output` branch and image are created by the workflow after it runs on GitHub. The image is in a collapsed section until expanded. See setup below. |
| YouTube and writing | Implemented, automated | Existing YouTube and Hashnode markers retain curated fallbacks; Dev.to has a profile-link fallback until its feed updates. |
| Contact and footer | Implemented | Includes profile counter and existing GitAnimals animation, both external. |
| Two-column project cards and animated hero | Deliberately omitted | Single-column cards and a static hero remain readable on narrow screens and reduce motion and service dependencies. |

## Automation setup

After these changes are approved and pushed, enable GitHub Actions if needed. Run **Contribution snake** using `workflow_dispatch` on the default branch, or wait for its daily schedule. It requires Actions permission to write repository contents and publishes only the generated SVG to an `output` branch, preserving other files there. Until the first successful run the snake image will not exist.

The existing **Latest YouTube Videos** and **Latest blog post workflow** update their respective marked blocks on schedule or manually. The blog workflow updates Hashnode and Dev.to separately. They require repository content write permission and network access to their feeds; the checked-in content remains visible if updates fail. The GitHub Actions default branch determines scheduled runs. Existing metrics and DevCard workflows are unchanged.
