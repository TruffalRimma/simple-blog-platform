# Branching Report

## Merge Statistics
- Total number of merges: 5
- Fast-forward merges: 1
- 3-way merges: 4
- Merges with conflicts: 2 (7ae9eaa Merge branch 'feature/design' was with conflict too)

## Branch History
$ git log --graph --oneline --all
*   163bac2 (HEAD -> main, origin/main) Merge branch 'documentation'
|\
| * 8b910ce (documentation) Add documentation
|/
*   b1b32a5 Merge feature/header-update with conflict resolution
|\
| * c2b9d8b Update header to v2.0
* | 76d9be2 Customize blog title
|/
*   7ae9eaa Merge branch 'feature/design'
|\
| * 4873130 Improve design and add navigation
* |   0119164 Merge branch 'feature/comments'
|\ \
| |/
|/|
| * c6b6360 Add comments section
|/
* 712d766 Add posts page and functionality
* cdfe2cc Initial project setup

## Lessons Learned
Merge types : Fast-forward and Three-way merge 
Merge strategies : ort, ours, octopus