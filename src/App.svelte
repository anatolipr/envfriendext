<script lang="ts">

    import Unsupported from './Unsupported.svelte'
    import { getPageVar } from './lib/chro'
    import type { Model, Project } from './modelTypes';
    import { readFile } from 'avos/src/util'

    let version = '0.0.11'

    let model: Model;

    let status: string | undefined = undefined;

    async function initializeModel(): Promise<void> {

        const projects: Project[] =
         JSON.parse(localStorage.getItem('projects') || '{"projects":[]}').projects;

        const windowEnv = await getPageVar('__getServerEnv');
        const details = await getPageVar('__efUseCnt');
        
        for (let i = 0; i < projects.length; i++) {
            const project = projects[i];
            const projEnv = await getPageVar('__getCurrentEnvironmentString', project.name)
            project.useCount = details[project.name]?.useCount || 0;
            const definedEnv: {[k:string]:boolean} = {};
            const envStr = details[project.name]?.envStr || projEnv;
            project.showEnvInExt = false;

            project.environments.forEach(env => {
                env.override = windowEnv !== envStr && envStr === env.id;
                env.selected = envStr === env.id;
                env.name = env.name ? env.name + ` (${env.id})` : env.id;
                definedEnv[env.id] = true;
            });

            if (!definedEnv[envStr]) {
                project.environments.push({
                    id: envStr,
                    override: true,
                    selected: true,
                    unconfigured: true,
                });
            }
        }


        if (!windowEnv) {
            status = "not supported"
        } else {
            model = {
                _imenvt_: windowEnv, projects
            };
            status = 'ok'
        }

    }

    initializeModel()

    async function __overrideEF(prj: string, env: string): Promise<void> {
        await getPageVar('__overrideEF', `${prj}:::${env}`)
        await initializeModel();
    }

    async function customEnv(prj: string): Promise<void> {
        let env: string | null  = prompt("enter environment (eg. http://localhost:2000");
        if (env !== null) {
            await __overrideEF(prj, env);
        }
    }

    async function uploadConfig(): Promise<void> {

        try {
            const file = await readFile();

            const parsed = JSON.parse(file);
            //TODO
            if (typeof parsed.projects !== 'object') {
                throw 'incorrect JSON';
            }

            localStorage.setItem('projects', file);

            initializeModel()
        } catch (e) {
            alert('Something went wrong. Please check the file format and try again')
        }
    }

    function toggleDisplayEnvironmentsInExt(proj) {
        proj.showEnvInExt = !proj.showEnvInExt;

        model.projects = [...model.projects];
    }

    function getSelectedEnvUsed(proj) {
        let selectedEnv;
        for (let i = 0; i < proj.environments.length; i++) {
            if (proj.environments[i].selected) {
                selectedEnv = proj.environments[i].id
            }
        }
        return selectedEnv;
    }

    function isOverriedApplied(proj){
        let isOverride = false;
        for (let i = 0; i < proj.environments.length; i++) {
            if (proj.environments[i].override) {
                isOverride = true;
            }
        }
        return isOverride
    }

</script>
{#if status !== 'ok'} <Unsupported /> {:else}
<div
    style="position: relative; width: 360px; height: 600px; overflow: scroll"
    class="cont"
    data-m="{JSON.stringify(model)}">
    <div style="top: 0px; left: 0px; position: sticky" class="header">
        <div style="width: 37px; height: 27px">
            <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="153.888 130.996 24.8119 20.589">
                <path
                    d="M 177.053 140.319 C 175.586 140.425 173.657 142.139 171.796 143.125 C 169.516 144.332 165.965 143.361 165.965 143.361 C 166.513 143.062 168.738 142.441 169.186 142.21 C 171.569 140.985 171.367 138.428 170.232 138.45 C 168.733 138.479 167.853 138.909 164.863 139.387 C 162.595 139.747 159.914 139.615 158.628 140.19 C 156.812 141.001 153.888 146.46 153.888 146.46 L 158.409 151.585 C 158.409 151.585 161.208 148.361 162.569 148.361 C 165.673 148.361 165.799 148.311 168.68 148.129 C 169.905 148.052 170.161 147.994 170.862 147.716 C 174.597 146.24 178.608 142.305 178.681 141.831 C 178.852 140.735 177.828 140.263 177.053 140.319 Z"
                    style="fill: currentColor;"
                    transform="matrix(1, 0, 0, 1, 1.4210854715202004e-14, 1.4210854715202004e-14)"></path>
                <path
                    d="M 157.959 135.401 L 162.064 131.666 L 163.044 132.789 L 160.319 135.334 L 163.177 137.83 L 162.114 139.019 L 157.959 135.401 Z M 168.129 137.913 C 168.45 137.913 168.788 137.83 169.143 137.662 C 169.497 137.495 169.774 137.327 169.974 137.16 L 170.273 136.909 L 171.038 137.846 C 170.927 138.036 170.755 138.254 170.522 138.5 C 170.29 138.745 170.054 138.955 169.816 139.128 C 169.578 139.301 169.262 139.457 168.869 139.597 C 168.475 139.736 168.068 139.806 167.647 139.806 C 166.75 139.806 166.019 139.463 165.453 138.776 C 164.888 138.089 164.606 137.204 164.606 136.121 C 164.606 134.759 164.999 133.565 165.786 132.537 C 166.572 131.51 167.492 130.996 168.545 130.996 C 169.353 130.996 169.982 131.225 170.431 131.683 C 170.88 132.141 171.104 132.783 171.104 133.609 C 171.104 134.1 171.021 134.659 170.855 135.284 L 170.522 135.636 L 166.368 136.021 C 166.556 137.283 167.143 137.913 168.129 137.913 Z M 168.129 132.722 C 167.642 132.722 167.232 132.92 166.899 133.316 C 166.567 133.712 166.373 134.218 166.318 134.832 L 169.143 134.48 C 169.176 134.223 169.193 134.011 169.193 133.844 C 169.193 133.096 168.838 132.722 168.129 132.722 Z M 177.802 135.284 L 173.697 139.019 L 172.716 137.897 L 175.442 135.351 L 172.583 132.856 L 173.647 131.666 L 177.802 135.284 Z"
                    style="fill: currentColor;"
                    transform="matrix(1, 0, 0, 1, 1.4210854715202004e-14, 1.4210854715202004e-14)"></path>
            </svg>
        </div>
        <div style="padding: 4px; font-size: 12px; text-align: right; flex: 1; color: #888">
            {'envfriend ' + version}
        </div>
    </div>
    <div class="server">
        <div style="flex-direction: column; display: flex; width: 100%">
            <div style="font-size: 11px; color: #999">environment default</div>
            <div style="font-size: 18px; font-weight: 500">{model._imenvt_}</div>
        </div>
    </div>
    {#each model.projects as proj}
    <div class="project">
        <div
            class="project-title"
            on:click="{() => toggleDisplayEnvironmentsInExt(proj)}"
            role="none">
            <div
                style="font-size: 14px; flex: 1; overflow-wrap: anywhere">
                {proj.name}
            </div>
            <div class="more-info">
                <div class="details current-override" class:overrideApplied={isOverriedApplied(proj)}>
                    {getSelectedEnvUsed(proj)}
                    {#if isOverriedApplied(proj)}
                    <span
                        class="icon-clear-override"
                        on:click|stopPropagation="{() => __overrideEF(proj.name, model._imenvt_)}"
                        role="none">✕</span>
                    {/if}
                </div>
            </div>
        </div>
        {#if proj.showEnvInExt}
            {#each proj.environments as env}
            <div
                class="env-line"
                on:click="{() => __overrideEF(proj.name, env.id)}"
                role="none">
                <div>{env.name || env.id}</div>
                {#if env.selected}
                <span class="icon-selected">✓</span>
                {/if}
            </div>
            {/each}
            <div
                class="env-line add-env"
                on:click|stopPropagation="{() => customEnv(proj.name)}"
                role="none">
                <span style="margin-right: 2px">+</span> add environment
            </div>
        {/if}
    </div>
    {/each}
    <div class="upload-btn" on:click="{uploadConfig}" role="none">
        <div
            style="width: 16px; height: 16px; display: flex; align-items: center; justify-content: center">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 256 256">
                <path
                    fill="white"
                    d="M240 136v64a16 16 0 0 1-16 16H32a16 16 0 0 1-16-16v-64a16 16 0 0 1 16-16h48a8 8 0 0 1 0 16H32v64h192v-64h-48a8 8 0 0 1 0-16h48a16 16 0 0 1 16 16M85.66 77.66L120 43.31V128a8 8 0 0 0 16 0V43.31l34.34 34.35a8 8 0 0 0 11.32-11.32l-48-48a8 8 0 0 0-11.32 0l-48 48a8 8 0 0 0 11.32 11.32M200 168a12 12 0 1 0-12 12a12 12 0 0 0 12-12"></path>
            </svg>
        </div>
        <div>upload configuration</div>
    </div>
</div>
{/if}

<style>
    .server {
      gap: 7px;
      padding: 11px 14px;
      background-color: #1a1a1a;
      display: flex;
      flex-direction: row;
      align-items: flex-end;
      justify-content: center;
    }

    .header {
      padding: 8px;
      background-color: #2e2e2e;
      flex-direction: row;
      justify-content: center;
      align-items: center;
      display: flex;
      align-self: stretch;
    }

    .project {
      padding: 0 10px;
      flex-direction: column;
      gap: 8px;
      display: flex;
    }

    .project-title {
      gap: 6px;
      padding: 10px 12px;
      border-radius: 5px;
      background-color: #2e2e2e;
      cursor: pointer;
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      border: 1px solid transparent;
    }
    .project-title:hover {
      border-color: #555;
      background-color: #333;
    }

    .more-info {
        display: flex;
        gap: 3px;
        width: 100%;
        margin-top: 2px;
    }

    .add-env {
        color: #666;
        font-size: 12px;
        margin-top: 2px;
    }
    .add-env:hover {
        color: #fff;
    }

    .details {
        font-size: 11px;
        line-height: 1;
        border-radius: 99px;
        background-color: #000000;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 4px 8px;
        min-height: 23px;
        box-sizing: border-box;
    }

    .current-override {
        width: fit-content;
        border-radius: 12px;
    }

    .overrideApplied {
        background-color: coral;
    }

    .env-line {
      padding: 4px 16px;
      font-size: 13px;
      font-weight: 200;
      cursor: pointer;
      justify-content: flex-start;
      align-items: center;
      gap: 8px;
      display: flex;
      overflow-wrap: anywhere;
      border-radius: 3px;
    }
    .env-line:hover {
      background-color: #2a2a2a;
    }

    .icon-selected {
      font-size: 12px;
      color: #fff;
      font-weight: 500;
    }

    .icon-clear-override {
      color: #fff;
      font-size: 11px;
      line-height: 1;
      cursor: pointer;
      margin-left: 6px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 15px;
      height: 15px;
      border-radius: 50%;
      transition: background-color 0.12s ease;
    }
    .icon-clear-override:hover {
      background-color: rgba(255, 255, 255, 0.3);
    }

    .cont {
      gap: 8px;
      border: 1px solid #444;
      background-color: #1a1a1a;
      display: flex;
      color: white;
      flex-direction: column;
      padding-bottom: 22px;
    }

    .upload-btn {
      gap: 6px;
      padding-left: 14px;
      padding-right: 14px;
      padding-top: 6px;
      padding-bottom: 6px;
      margin-top: auto;
      font-size: 13px;
      font-weight: 300;
      border-radius: 5px;
      background-color: #333;
      cursor: pointer;
      display: flex;
      align-items: center;
      align-self: center;
      border: 1px solid transparent;
    }
    .upload-btn:hover {
      border-color: #555;
      background-color: #3a3a3a;
    }
    .upload-btn:active {
      background-color: #b5b5b5;
      transition: background-color 0.2s;
    }
    * {box-sizing: border-box}
</style>
