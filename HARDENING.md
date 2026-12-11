<!-- markdownlint-disable -->

# Hardening Report: Azure--acr-build/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Azure--acr-build/v1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Rule (b) violation: entrypoint.sh expands multiple workflow-caller-controlled environment variables without double-quoting, allowing shell metacharacter injection. Unquoted expansions include: `${INPUT_BUILD_ARGS}` (line 8), `${INPUT_SERVICE_PRINCIPAL}` (line 22), `${INPUT_SERVICE_PRINCIPAL_PASSWORD}` (line 22), `${INPUT_TENANT}` (line 22), `${INPUT_REGISTRY}` (line 25), `${INPUT_DOCKERFILE}` (line 25), `${INPUT_REPOSITORY}` (line 25), `${INPUT_TAG}` (line 25), `${INPUT_BRANCH}` (line 25), `${INPUT_FOLDER}` (line 25), and `${GIT_ACCESS_TOKEN_FLAG}` (line 25). These are all set from Docker action inputs supplied by the calling workflow and must be double-quoted to prevent command injection via shell metacharacters (`;`, `|`, `&`, `$(...)`, etc.).

Locations:

- `entrypoint.sh:8`
- `entrypoint.sh:22`
- `entrypoint.sh:25`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index c667c63..420eb2f 100644
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -5,14 +5,18 @@ INPUT_DOCKERFILE=${INPUT_DOCKERFILE:-Dockerfile}
 INPUT_TAG=${INPUT_TAG:-${GITHUB_SHA::8}}
 INPUT_BRANCH=${INPUT_BRANCH:-master}
 IMAGE_PART=""
+BUILD_ARGS_ARRAY=()
 if [ -n "$INPUT_BUILD_ARGS" ]; then
-        BUILD_ARGS=`echo -n ${INPUT_BUILD_ARGS:-''} |jq -j '.[] | keys[] as $k | values[] as $v |  "--build-arg \($k)=\"\($v)\" "'`
+        BUILD_ARGS=`echo -n "$INPUT_BUILD_ARGS" |jq -j '.[] | keys[] as $k | values[] as $v |  "--build-arg \($k)=\"\($v)\" "'`
+        while IFS= read -r -d '' t; do BUILD_ARGS_ARRAY+=("$t"); done \
+          < <(printf '%s' "$BUILD_ARGS" | xargs printf '%s\0')
 fi
 
 if [ "$INPUT_IMAGE" != "" ]; then
         IMAGE_PART="/${INPUT_IMAGE}"
 fi
 
+GIT_ACCESS_TOKEN_FLAG=""
 if [ -n "$INPUT_GIT_ACCESS_TOKEN" ]; then
         GIT_ACCESS_TOKEN_FLAG="${INPUT_GIT_ACCESS_TOKEN}@"
 fi
@@ -20,7 +24,7 @@ fi
 echo "Building Docker image ${INPUT_REPOSITORY}${IMAGE_PART}:${INPUT_TAG} from ${GITHUB_REPOSITORY} on ${INPUT_BRANCH} and using context ${INPUT_FOLDER} ; and pushing it to ${INPUT_REGISTRY} Azure Container Registry"
 
 echo "Logging into azure.."
-az login --service-principal -u ${INPUT_SERVICE_PRINCIPAL} -p ${INPUT_SERVICE_PRINCIPAL_PASSWORD} --tenant ${INPUT_TENANT}
+az login --service-principal -u "${INPUT_SERVICE_PRINCIPAL}" -p "${INPUT_SERVICE_PRINCIPAL_PASSWORD}" --tenant "${INPUT_TENANT}"
 
 echo "Sending build job to ACR.."
-az acr build -r ${INPUT_REGISTRY} ${BUILD_ARGS} -f ${INPUT_DOCKERFILE} -t ${INPUT_REPOSITORY}${IMAGE_PART}:${INPUT_TAG} https://${GIT_ACCESS_TOKEN_FLAG}github.com/${GITHUB_REPOSITORY}.git#${INPUT_BRANCH}:${INPUT_FOLDER}
+az acr build -r "${INPUT_REGISTRY}" "${BUILD_ARGS_ARRAY[@]}" -f "${INPUT_DOCKERFILE}" -t "${INPUT_REPOSITORY}${IMAGE_PART}:${INPUT_TAG}" "https://${GIT_ACCESS_TOKEN_FLAG}github.com/${GITHUB_REPOSITORY}.git#${INPUT_BRANCH}:${INPUT_FOLDER}"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

I fixed both findings in entrypoint.sh. The az login and az acr build calls now double-quote every input they use: service principal, password, tenant, registry, dockerfile, repository, tag, branch, folder and the git URL. The build-args input is now quoted before it goes to jq. GIT_ACCESS_TOKEN_FLAG and BUILD_ARGS now start out empty. jq's build-arg output goes into a bash array split the same way upstream's unquoted ${BUILD_ARGS} was, and the array is expanded quoted. I did not use the previous harden's xargs split, because xargs would strip the literal quotes that jq puts in and give az different arguments than upstream did. The image is mcr.microsoft.com/azure-cli, so bash is available. I left action.yml and the Dockerfile as they were; the Dockerfile's base image is not pinned to a digest, but no finding covered it. Nothing was run to test the change.

