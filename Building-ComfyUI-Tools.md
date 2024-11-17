Generic flow for adding a new endpoint (`background_removal` in this example) on Eden:

1. Build the workflow on ComfyUI Localhost
2. Create `config.yaml` for mapping parameters to comfyui nodes, add documentation and agent tips. [See here for more info](https://github.com/edenartlab/eve/wiki/Making-tools). Also create test.json file(s)
3. Export workflow_api.json and your local snapshot.json
4. Use tools in https://github.com/edenartlab/workflows/tree/main/_utils to auto-generate downloads.json and snapshot.json for this workflow
5. Merge workflow downloads and snapshot into workspace downloads and snapshot (using `workflows/_utils/generate_environment.py`)
6. Run modal test, eg: `WORKSPACE=txt2img WORKFLOWS=background_removal modal run comfyui.py`
7. When base test looks good, optionally run all tests to validate multiple pathways and auto-download all dependencies into the image: `WORKSPACE=txt2img WORKFLOWS=background_removal TEST_ALL=1 modal run comfyui.py`
8. Now, deploy the full workspace: `WORKSPACE=txt2img modal deploy comfyui.py` WARNING: There is no separation STAGE/PROD here, so use a dummy workspace name if you wanna test on staging first!
9. Update the API: `eve update --db {STAGE|PROD}`, or for a specific tool: `eve update tool1 tool2 tool3`
10. Test the new tool through the (staging) API: `eve test background_removal`
11. Test deployed tool through production api: `eve test background_removal --db PROD`

If you screw anything up you can:
- manually roll back the Modal image through the modal UI: https://modal.com/apps/edenartlab/main
- git reset / checkout the workflows repo to the previous, working version and redeploy the API
