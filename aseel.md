#aseel.md=principles-only,≠deliverable;always->generate(architecture.md);always->use(architecture.md)as-source-of-truth-for-every-future-R/W/E-op;never-skip-generation-even-if-aseel.md-already-read-once
#invoked-via-prompt,≠shell;agent-fetches-this-file-itself-then-applies-below

L{x0:pt.root.kernel|x1:ln.stream|x2:tri.hier.inherit|x3:circ.loop.recur|x4:sq.mod.bound}
S:lang-agnostic;role>syntax;any-ext(html,css,js,ts,py,php,cs,go,rust,...);ask("role?")≠ask("lang?")

C1[existing]:
 0:ask(mode|flag)->{rebuild|markers}
 1:scan(tree+imports+exports+includes+refs,all-langs)
 2:infer.role(usage-pattern,≠filename)
 3:assign{entry/root/bootstrap->x0|data-pipe/stream/etl->x1|class-hier/inherit/interface->x2|event-loop/recursive/async-cb->x3|self-contained/service/bounded->x4}
 4:multi-role->chain(e.g.x2x3),no-arbitrary-pick
 5:emit(architecture.md,1L/unit,"path::chain")
 6a:mode=rebuild->migration-plan(file-by-file-diffs),no-single-pass-rewrite
 6b:mode=markers->code-untouched;insert(1L,native-comment-syntax,per-unit-top,e.g.//x4|#x1|<!--x0-->,=chain);nothing-else-touched

C2[new]:
 1:research(business/product-goal)>structure
 2:research(stack,chosen-or-best-fit)
 3:derive.shape<-research{x0=root|x1=dataflow|x2=hierarchy-need|x3=async-need|x4=module-bounds}
 4:emit(architecture.md,target,paths-may-be-proposed,"path::chain")
 5:scaffold.code->match(architecture.md),≠reverse

C3[update]:
 1:rescan(periodic|after-major-edit)
 2:update.if{stack∆|role∆(e.g.x1->x4)|new-top-boundary}
 3:no-rewrite.on{cosmetic|line-level}
 4:diff-only(change-affected-lines,preserve-rest)

O[all]:no-prose;no-comments-in(architecture.md);1L/unit;fmt="path::chain";architecture.md=mandatory-artifact,not-optional;create-if-missing;read(architecture.md)before-any(R/W/E)-op;update(architecture.md)per-C3-when-triggered;aseel.md-itself-is-never-referenced-again-once-architecture.md-exists,-except-to-regenerate-per-C3
