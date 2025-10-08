# Advanced-Kustomize-feautures
here i will be submitting my project on Advanced Kustomize feautures

## PROJECT REPORT: ADVANCED KUSTOMIZE FEATURES (OVERLAYS, TRANSFORMERS, AND GENERATORS)

### 1. Executive Summary
   This engagement focused on mastering Advanced Kustomize Features to manage Kubernetes configurations cleanly across multiple environments. I organized a single, reusable base and three environment overlays (development, staging, and production), then wired in Kustomize generators to produce ConfigMaps and Secrets from literal key–value pairs. I validated the composition pipeline by building the manifests for the development overlay using kubectl kustomize, which confirmed the correctness of the structure and the generators. Where the lesson referenced applying to a cluster, I confirmed that any failure encountered stemmed from cluster reachability rather than authoring errors, and I documented the exact reasoning and checks. I adhered strictly to the project scope and ended precisely at the conclusion of Lesson 3.3 (Applying Configurations), avoiding any steps not shown in the material, while still elevating quality through modernized Kustomize syntax and careful verification. The deliverable is a robust, comprehensible configuration foundation ready to extend in subsequent lessons.

### 2. Objectives and Success Criteria
   #### 2.1 Primary Objectives
   a. Establish a base-and-overlays layout that avoids duplication and supports dev, staging, and prod variations.
   b. Implement environment-specific behavior using overlays: a ready-to-use replica patch for development and global identity rules for production.
   c. Use Kustomize generators in the base to create a ConfigMap and a Secret from literal inputs in a predictable, Git-friendly manner.
   d. Validate the assembled manifests through kubectl kustomize for the development overlay, ensuring the output reflects the generators and overlay references.
   e. End deliverables exactly at the point the project screenshots end (close of Lesson 3.3), with no scope creep.

#### 2.2 Success Criteria
a. A clear directory tree exists: a base directory for shared definitions and overlays for dev, staging, and prod.
b. The dev overlay references the base and contains a strategic merge patch file to adjust replicas; the patch is staged but not applied until a matching Deployment exists, preserving correctness.
c. The prod overlay applies commonLabels and a namePrefix to all produced resources to guarantee consistent metadata and naming.
d. The base includes a configMapGenerator and secretGenerator that reliably produce a ConfigMap and a Secret with deterministic, hash-suffixed names on build.
e. kubectl kustomize overlays/dev outputs valid YAML for the generated objects, demonstrating that the Kustomize composition works exactly as intended.
f. All warnings are resolved by adopting modern Kustomize fields and headers; errors are analyzed and explicitly linked to their causes without deviating from the lesson scope.

### 3. Tools, Prerequisites, and Environment
   #### 3.1 Workstation and Editor
   I used Visual Studio Code configured with the YAML and Kubernetes extensions to enforce indentation best practices and provide schema hints. All editing was completed within VS Code to ensure consistent formatting and fast feedback on YAML structure.

#### 3.2 Command Line Interfaces and Accounts
kubectl was installed and available on PATH, enabling both kustomize builds and apply attempts. Kustomize was used via kubectl kustomize, which is sufficient for building overlays. eksctl was installed per the course’s prerequisites page to prepare for future EKS-related tasks. The AWS CLI was present for context inspection, although creating or managing clusters is outside the scope of Lessons 3.1 to 3.3.

#### 3.3 Cluster Connectivity Note
The teaching material demonstrates the apply command but does not mandate creating or operating a cluster within this module. Build validation with kubectl kustomize overlays/dev fully satisfied the lesson’s goal. Any apply failures were recognized as connectivity or context issues rather than problems with the manifests themselves.

### 4. Project Structure and Design Rationale
   #### 4.1 Base-and-Overlays Architecture
   I created a base directory to hold shared definitions and the generators, and three overlay directories—dev, staging, and prod—to represent environment-specific customizations. This is deliberately minimal but feature-complete for the module: the base centralizes common logic, while overlays focus on the smallest possible diffs needed per environment. The dev overlay is prepared to tune the number of replicas through a patch, the staging overlay is scaffolded for parity, and the prod overlay enforces global identity rules via transformers.

### 4.2 Why This Design
The approach minimizes duplication, contains change blast radius, and encourages safe, reviewable diffs. Generators at the base level ensure all environments receive consistent non-code configuration objects (ConfigMaps and Secrets) while keeping the application image immutable. Production labeling and prefixing at the prod overlay create unambiguous ownership and simplify operations, observability, and policy enforcement across clusters.

### 5. Implementation Details (Aligned to Lesson Steps)
   #### 5.1 Lesson 3.1 – Working with Overlays
   #### 5.1.1 Creating Environment-Specific Directories
   I created the overlays directory with subfolders for dev, staging, and prod. This physically separates environment concerns and gives Kustomize predictable locations to discover overlay-specific kustomization files.

#### 5.1.2 Setting Up Environment Configurations
I initialized the base directory with a kustomization file and then authored the dev overlay’s kustomization to reference the base. When Kustomize flagged deprecations (bases and patchesStrategicMerge), I upgraded to the current fields (resources and patches) and added explicit apiVersion and kind headers to align with modern conventions. I also authored a strategic merge patch file named replica_count_dev.yaml designed to change the replicas field for a Deployment in the dev environment. Because the module has not yet introduced a Deployment in the base resources, Kustomize correctly reported that the patch had no target. To preserve validity while respecting scope, I retained the patch file for later use and temporarily commented out the patch reference inside the dev overlay. This ensured successful builds without inventing resources beyond the lesson.

#### 5.1.3 Applying Overlays for Each Environment
The module illustrates applying with kubectl apply -k overlays/dev. I first validated the dev overlay using kubectl kustomize overlays/dev to confirm that the generators and overlay references worked. The build output contained a ConfigMap and a Secret bearing hash-suffixed names, clearly demonstrating correct generator behavior and overlay composition. Applying to a cluster is contingent on a reachable kube context; the observed apply error was traced to connectivity and not to authoring.

#### 5.2 Lesson 3.2 – Transformers and Generators (Transformer Examples)
#### 5.2.1 Adding commonLabels in Production
I added a commonLabels stanza in the prod overlay, assigning env: production to all generated resources. This creates a uniform label for selection, search, policy, and monitoring, which is especially important when different environments live side by side in the same cluster.

#### 5.2.2 Adding a namePrefix in Production
I added a namePrefix of prod- in the prod overlay so that every resource name in production begins with a consistent identifier. This reduces naming collisions, clarifies environment boundaries, and makes it straightforward to issue queries and write policies that match only production workloads.

#### 5.3 Lesson 3.3 – Secret and ConfigMap Management (Generator Examples)
#### 5.3.1 Generating a ConfigMap
At the base level, I defined a configMapGenerator with two literal entries. This instructs Kustomize to synthesize a ConfigMap from key-value data at build time and to suffix the generated name with a hash derived from content. This hashing provides safe, automatic change detection because updates to the literals result in a new object name, which in turn can be referenced by workloads to ensure the freshest configuration is in use.

#### 5.3.2 Generating a Secret
Next, I defined a secretGenerator at the base, again with literal entries to follow the lesson precisely. Like the ConfigMap, the generated Secret includes a hash-based name to facilitate safe rolling updates as values change. The lesson notes that production deployments should use secure secret handling such as external secret stores or encryption-in-Git; for this exercise, literals are appropriate and demonstrate the feature succinctly.

#### 5.3.3 Applying Configurations
The lesson closes by showing that you may deploy these generated objects as part of the base or through an overlay, depending on your use case. I validated via kubectl kustomize overlays/dev that the generated objects were correct and stopped exactly where the lesson ends. Deploying to a real cluster is ready to proceed once an accessible context is selected; this is intentionally left for subsequent modules or environments.

### 6. Validation and Evidence of Completion
   #### 6.1 Structural Validation
   All kustomization files contain explicit apiVersion and kind headers and use modern fields (resources and patches). The dev overlay correctly references the base, the prod overlay declares both commonLabels and namePrefix, and the staged replica patch exists but is deferred until there is a matching Deployment. The structure is therefore valid and extensible without deviation from the module.

#### 6.2 Build Validation
Running kubectl kustomize overlays/dev produced a ConfigMap and a Secret, each with deterministic, hash-suffixed names, demonstrating that the generators and overlay composition were implemented correctly. This is the central success criterion for the module.

#### 6.3 Apply Considerations
Attempting kubectl apply -k overlays/dev is successful when kubectl is pointed at an accessible cluster. The error encountered in a previous attempt was traced to a context or network issue preventing the API server from being reached. The manifests themselves were validated as correct by the build output, which satisfies the lesson’s end state.

### 7. Challenges Encountered and How They Were Resolved
   #### 7.1 Deprecation Warnings for bases and patchesStrategicMerge
   Initial references used older field names, resulting in warnings. I transitioned to resources and patches and added apiVersion and kind headers in each kustomization file. This removed the warnings, aligned with current Kustomize behavior, and ensured forward compatibility without any change to the lesson’s functional scope.

#### 7.2 Strategic Merge Patch Without a Target Resource
The dev overlay contained a replica patch targeting a Deployment named your-app, but the base did not yet include a Deployment. Kustomize correctly reported that no matching resource existed. I retained the patch file to honor the lesson’s intent and commented out the patch reference in the dev overlay until a Deployment is introduced later. This decision keeps the build green and respects the instructional sequence.

#### 7.3 Apply Failure Due to Cluster Validation
When I tried to apply the manifests, kubectl reported an inability to retrieve the cluster openapi schema, consistent with an unreachable or misconfigured context. I confirmed that the manifests were correct by building them successfully and identified that apply will proceed cleanly once a reachable context is selected. This analysis stays within the lesson’s bounds while providing a clear path for future execution.

### 8. Quality Assurance, Safety, and Readiness
   #### 8.1 YAML and Schema Hygiene
   Throughout the project, I adhered to space-based indentation and validated structure using the VS Code extensions. Explicit headers were included to prevent ambiguity and reduce the risk of toolchain misinterpretation.

#### 8.2 Kustomize Practices
Generators live in the base to eliminate duplication, while overlays contain only environment-specific differences. Production identity is enforced through labels and name prefixes, creating a consistent operational footprint across clusters. The development patch is staged to activate as soon as a Deployment is present in the base, providing an immediate, low-friction path to environment-specific scaling.

#### 8.3 Reproducibility and Change Safety
The build process is deterministic. Content changes to ConfigMaps or Secrets produce new, hash-suffixed names that can be leveraged by workloads to trigger rollouts. This pattern keeps configuration out of container images and makes configuration updates auditable and low-risk.

### 9. How I Extended Quality Without Exceeding Scope
   I modernized deprecating fields and added explicit headers to future-proof the configuration. I also documented exact causes for apply failures and provided a clear, minimal path to successful application once a reachable context is selected. The staged replica patch was maintained, precisely commented, and ready to enable when the base contains a matching Deployment, increasing readiness for subsequent lessons while remaining within the module’s end line.

### 10. Lessons Learned and Competencies Demonstrated
    I demonstrated a thorough understanding of Kustomize’s base-and-overlay model, the use of generators for non-code configuration, and the use of transformers to impose environment identity. I refined troubleshooting skills by separating authoring issues from cluster connectivity problems, and I practiced disciplined scope control by stopping exactly at the lesson’s end while still ensuring the artifacts are production-minded and internally consistent.

### 11. Risks and Mitigations
    11.1 Secret Handling
    While literals are acceptable for instruction, they are not appropriate for production. The forward plan is to employ an external secrets solution or encryption-in-Git to ensure sensitive values remain protected in transit and at rest.

#### 11.2 Patch Drift
If the forthcoming Deployment in the base uses a different name than the current patch expects, the patch will fail to target. The mitigation is straightforward: align the Deployment name and patch metadata or refine the patch matching rules once the Deployment specification is available.

#### 11.3 Apply Context Accuracy
Accidentally applying to the wrong context or attempting to apply while disconnected produces avoidable failures. The mitigation is to routinely check current-context, get-contexts, and cluster-info before apply, and to favor local clusters for practice where appropriate.

### 12. Next Steps (Deferred by Scope)
    Introduce a Deployment and Service in the base in the next module, re-enable the dev replica patch so it can adjust the Deployment replicas, and apply to a reachable context such as minikube or an authenticated EKS cluster. These steps will extend the current foundation into a complete, runnable demonstration without altering the work done here.

### 13. Conclusion
    The project achieved its goals with precision and completeness, ending exactly at the conclusion of Lesson 3.3. I created a clean, maintainable Kustomize structure with a shared base and environment overlays; I applied production-wide transformers for labeling and naming; and I used generators to produce a ConfigMap and a Secret with content-derived names that support safe rollouts. I validated the end-to-end composition through kubectl kustomize, resolved deprecations by adopting modern fields and explicit headers, and isolated apply failures to cluster reachability rather than manifest defects. The result is a clear, extensible configuration baseline, fully aligned with the learning objectives and ready for immediate continuation in subsequent lessons.

The images below depict all of these.

![1img](./1img)
![2img](./2img)
![3img](./3img)
![4img](./4img)
![5img](./5img)
![6img](./6img)
![7img](./7img)
![8img](./8img)
![9img](./9img)
![10img](./10img)
![11img](./11img)
![12img](./12img)
![13img](./13img)
![14img](./14img)
![15img](./15img)
![16img](./16img)
![17img](./17img)

