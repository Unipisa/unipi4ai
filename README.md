# UniPi4AI

[Italiano](README.it.md) | **English**

A multi-AI skill and plugin from the University of Pisa that helps users navigate public university information, procedures, and services using verifiable institutional sources.

## Installation

### OpenAI: ChatGPT and Codex

To install the plugin from the repository with Codex:

```text
codex plugin marketplace add Unipisa/unipi4ai
```

Then open `/plugins`, select the **UniPi4AI** marketplace, and install **Università di Pisa**. Restart the client if the plugin does not appear immediately.

OpenAI organization administrators can also download the [complete plugin package](downloads/unipi4ai-openai-plugin-1.0.0.zip) and upload it from the **Plugins** section. Uploading a package does not publish it in the public directory: publisher verification and OpenAI review are still required.

[Official OpenAI plugin documentation](https://developers.openai.com/plugins/build/plugins)

### Claude

In Claude Code, add the repository as a marketplace and install the plugin:

```text
/plugin marketplace add Unipisa/unipi4ai
/plugin install unipi4ai@unipi4ai
```

In Claude.ai, download the [complete UniPi skill](downloads/unipi-router-1.0.0.zip), open the skill manager, select **Add skill**, and upload the ZIP file. Custom skill availability depends on the subscription plan and organization settings.

[Official Anthropic Agent Skills documentation and collection](https://github.com/anthropics/skills)

### Gemini

With Gemini CLI, install the repository directly as an extension:

```text
gemini extensions install https://github.com/Unipisa/unipi4ai
```

Restart any Gemini CLI sessions that were already open. The extension loads the UniPi instructions and uses the router to select the relevant domain.

[Official Gemini CLI Extensions documentation](https://google-gemini.github.io/gemini-cli/docs/extensions/)

### Open systems and local models

If the agent supports the Agent Skills format, install the [complete UniPi skill](downloads/unipi-router-1.0.0.zip) in the skill directory used by that system.

If the model or agent does not support dynamic routing:

1. download the specialist skill from the table below;
2. extract the ZIP file into the agent's skill directory;
3. load `SKILL.md` as the skill instructions;
4. make `references/facts.md` available as context;
5. also apply the common rules from `unipi/SKILL.md`, included in the complete package.

In this mode, the domain is selected in the agent configuration rather than during the conversation.

## Downloads

| Package | Recommended use | Download |
|---|---|---|
| Complete OpenAI plugin | ChatGPT, Codex, and OpenAI portal uploads | [ZIP](downloads/unipi4ai-openai-plugin-1.0.0.zip) |
| Complete UniPi router | Claude, Agent Skills systems, and multi-domain routing | [ZIP](downloads/unipi-router-1.0.0.zip) |
| WIS | International students, pre-enrolment, visas, and foreign qualifications | [ZIP](downloads/unipi-wis-1.0.0.zip) |
| Open semester | Medicine, Dentistry, Veterinary Medicine, and related degree programmes | [ZIP](downloads/unipi-semestre-aperto-1.0.0.zip) |
| Postgraduate master's programmes | First- and second-level University Master's programmes | [ZIP](downloads/unipi-master-1.0.0.zip) |
| Erasmus+ | EU Erasmus+ mobility | [ZIP](downloads/unipi-erasmus-1.0.0.zip) |
| Student careers and tuition | Careers, graduation, transfers, tuition fees, and the Alice portal | [ZIP](downloads/unipi-carriera-contribuzione-1.0.0.zip) |

SHA-256 checksums for all archives are available in [downloads/SHA256SUMS.txt](downloads/SHA256SUMS.txt).

## Coverage

- international students and WIS procedures;
- the open semester;
- University Master's programmes;
- Erasmus+ mobility;
- student careers and tuition;
- other UniPi services through the general router and official public sources.

The plugin does not replace University offices in individual decisions and must not invent procedures, deadlines, fees, requirements, or contact details.

## Ask without installing

The [public AI starter guides](docs/ask/README.md) provide copyable prompts for asking simple questions through ChatGPT, Claude, Gemini, or another system. The guides are currently in Italian and instruct the AI to answer in the user's language. Complex, personal, or cross-domain requests are directed to the specialist skill or the complete UniPi router.

## Technical details

Architecture, package structure, routing, sources, and maintenance are described in [docs/approfondimento-tecnico.md](docs/approfondimento-tecnico.md) (Italian).

## Support and licence

Report problems and proposals through [GitHub Issues](https://github.com/Unipisa/unipi4ai/issues).

Use of the skill is governed by the [UniPi4AI Terms of Use](docs/terms-of-use.md). The [UniPi4AI Privacy Notice](docs/privacy-policy.md) explains that the skill does not collect personal data or send conversations to the University of Pisa; data entered into an AI platform is handled under that provider's own terms and privacy notice.

The code and skills are distributed under the [MIT licence](LICENSE). The University of Pisa mark included in this repository must be used without changing its design, proportions, or colours and in accordance with the University's visual identity guidelines.
