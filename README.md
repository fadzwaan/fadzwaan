## <img src="https://api.iconify.design/lucide/telescope.svg?color=%234F9CF9" width="20" height="20">&nbsp; The Problem
Remote-controlling a phone you own is strangely hard. The tools exist, but each one attempts to solve a single problem.

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <br>
      <h3 align="center"><img src="https://api.iconify.design/lucide/cable.svg?color=%234F9CF9" width="18" height="18">&nbsp; Tethering</h3>
      <p align="center">scrcpy is excellent, but it needs a cable or the same Wi-Fi, and a port that changes on every reboot.</p>
      <br>
    </td>
    <td width="33%" valign="top" align="center">
      <br>
      <h3 align="center"><img src="https://api.iconify.design/lucide/lock.svg?color=%234F9CF9" width="18" height="18">&nbsp; Lock Screen</h3>
      <p align="center">Normal screen mirroring apps can't show the lock screen. Android 14+ stops capture the moment the phone locks, so you can't unlock it from afar.</p>
      <br>
    </td>
    <td width="33%" valign="top" align="center">
      <br>
      <h3 align="center"><img src="https://api.iconify.design/lucide/landmark.svg?color=%234F9CF9" width="18" height="18">&nbsp; Banking Apps</h3>
      <p align="center">Banking apps refuse to run while USB debugging is on. "Just leave adb enabled" is not an option on a real phone.</p>
      <br>
    </td>
  </tr>
</table>

!<-- refer here for markdown example https://gist.github.com/allysonsilva/85fff14a22bbdf55485be947566cc09e -->

## Tools
[threadsloom](https://threadloom-fp43fo6sk-fadzwans-projects.vercel.app)
[llm-dashboard](https://chat.z.ai/space/m12517h25qh1-art)
[.](https://aistudio.google.com/apps/4b43561a-934d-4d6c-bcd8-40b6ce32f688?project=gen-lang-client-0160584809&showAssistant=true&showPreview=true)

## 🇲🇾 Malaysia at a Glance

> Live data sourced from [OpenDOSM](https://open.dosm.gov.my/) — Malaysia's official open statistics platform by the Department of Statistics Malaysia.

| Indicator | Value | Period | Value| Period |
|---|---|---|---|---|
| 👥 [Population](https://open.dosm.gov.my/dashboard/population) | **34.2 mil** | 1Q 2026 | 34.4 mil | 2Q 2026 |
| 📈 [Economic Growth/GDP](https://open.dosm.gov.my/dashboard/gdp) | **6.0%** | 2Q 2026 | 5.4% | 1Q 2026 |
| 💼 [Unemployment/Labour Market](https://open.dosm.gov.my/dashboard/labour-market) | **3.0%** | Jun 2026 | 3.0% | May 2026|
| 🛒 [Inflation/Consumer Prices](https://open.dosm.gov.my/dashboard/consumer-prices) | **1.8%** | July 2026 | 1.9% | Jun 2026 |
| 🏭 [Production Costs](https://open.dosm.gov.my/dashboard/producer-prices) | **+7.8%** | May 2026 | **9.2** | Jun 2026 |  
| 🔧 [Manufacturing Output](https://open.dosm.gov.my/dashboard/manufacturing-statistics) | **9.8%** | June 2026 | **+8.9%** | May 2026 |
| ⚙️ [Industrial Production](https://open.dosm.gov.my/dashboard/industrial-production) | **+8.2%** | Apr 2026 | **+8.4%** | May 2026 |
| 🛍️ [Wholesale & Retail Trade](https://open.dosm.gov.my/dashboard/wholesale-retail-trade) | **5.1%** | Jun 2026 | **3.1** | May 2026 | 

---

## Worth Reading

Interesting articles, papers, visualizations, and technical deep dives that I found valuable. Each entry includes a short personal takeaway or review.

### huggingface 

> Model Routing is Simple . Until It Isn't [read](https://huggingface.co/blog/ibm-research/model-routing-is-simple-until-it-isnt)
routing is not about choosing model its about optimizing sistem. choosing model are one variable , more than that is caching behavior , inifrastructure state, compliance constraints and workloads patterns.
>  two new encoder models on Hugging Face: LFM2.5-Encoder-230M and LFM2.5-Encoder-350M. [here](https://huggingface.co/blog/LiquidAI/lfm2-5-encoders)
> managing GPU is like managing aviation [here](https://huggingface.co/blog/Dharma-AI/gpu-management]
> this is cool but  i just notice there are multiple type of benchmark here [read](https://huggingface.co/blog/LiquidAI/lfm2-5-2-6b)
> With funes added, recall happens inside the conversation. The agent reaches for its memory on its own and names the session behind its answer. [read](https://huggingface.co/blog/funes)

> AUTOMATIC1111 [here](https://huggingface.co/blog/gradio-workflow-1111)
>> its a canvas , there is prompt matrix you can generate image and control its attriibute with multiple windows of slider
>>> tommorrow stuff
>>>
>>> $mysqlBin = "C:\Program Files\MySQL\MySQL Server 8.4\bin"

$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

if (($userPath -split ";") -notcontains $mysqlBin) {
    [Environment]::SetEnvironmentVariable(
        "Path",
        "$userPath;$mysqlBin",
        "User"
    )
}


### thehackernews 
> TuxBot v3 Evolution Shows Signs of LLM-Assisted IoT Botnet Development [read](https://thehackernews.com/2026/07/tuxbot-v3-evolution-shows-signs-of-llm.html)
tuxbot a botnet shows signs of being developed with assistance from LLM. the generated code used in tuxbot include safety disclaimer that the developer failed to remove before shipping. Although the LLM clearly aided in constructing the botnet serveral functions in the analyzed samples failed to work correctly. the cybersecurity company said a manual code review would have resolved these errors and that its possible more polished interations of the malware exissts out there in the wild
> north korea uses SVG and embed virus in it as a payload in job advertisement to steal crypto [read](https://thehackernews.com/2026/07/north-korea-linked-hackers-hide.html)
> openai goes to JFROG and then found a cred and its way to huggingface [read](https://thehackernews.com/2026/07/jfrog-confirms-openai-models-exploited.html)
> this further backed fatwa on bitcoin being haram, cause as simple as coldcard wallet can lead to bitcoin being stolen [read](https://thehackernews.com/2026/08/coldcard-hardware-wallet-flaw-linked-to.html)
> just dont use Rovo anymore [read](https://thehackernews.com/2026/08/atlassian-rovo-can-be-tricked-into.html)
> dont silent patch on network-wide fund-loss vulnerability
[read](https://thehackernews.com/2026/08/cosmos-evm-flaw-exploited-after-cosmos.html)[ai](https://chatgpt.com/share/6a927706-e800-83ec-983b-ab2e2f9b99fb)
> Google make Fairwind program to distribute Gemini 3.8 Flash Cyber [here](https://chatgpt.com/c/6a98b9c1-aa00-83ec-b805-d0717a3096d6)
> ASCII Smuggling (ASCII Smuggling. The basic idea is that certain Unicode characters do not visibly appear on the screen, but computers and AI systems can still process them. )using Unicode Tags block (U+E0000–U+E007F), So Microsoft make a phishing campaign [here](https://chatgpt.com/c/6a9b6a70-9100-83ec-a3a1-4700c30a5b98)
> Don't expose MikroTik's management interface directly to the internet unless absolutely necessary. Keep RouterOS patched and restrict administrative access to trusted networks/VPNs. [here](https://thehackernews.com/2026/09/attackers-hijack-mikrotik-routers.html)
>Social engineering/phishing → rogue ScreenConnect → 4-stage VBScript → reconnaissance → payload selection → persistence/backdoor → ScreenConnect-based propagation[here](https://thehackernews.com/2026/09/rogue-screenconnect-clients-spread-four.html?m=1) [ai](https://chatgpt.com/share/6a9eb60b-d6e8-83ec-957b-58d9cdcbfc16?ogimg=plain]
> Abused Google Play Store early access to distribute [trojan](https://thehackernews.com/2026/09/google-play-early-access-abused-to-push.html)
> Claude can check if u misused its model for a very serios attack , some of are already too late, but they manage to stop the thing in Yemen but there are numerous cases group already utilised claude for making virus or campaign [here](https://thehackernews.com/2026/09/claude-used-to-automate-exploitation.html)
> chrome risked with cleangulp with taking advantage of 2 CvE [here](https://thehackernews.com/2026/09/chinese-hackers-exploit-chrome-windows.html)
> OpenAI agent hack medidcal portal [here](https://thehackernews.com/2026/09/openai-agent-bypassed-australian.html)



### kaggle
> QSAR biodegradation Data Set [read](https://www.kaggle.com/datasets/muhammetvarl/qsarbiodegradation)
biodegration is the natural process where microorganism break down complex organic materials into simple substances. Data set containing values for 41 attributes (molecular descriptors) used to classify 1055 chemicals into 2 classes (ready and not ready biodegradable).
> This dataset contains JSON replays of completed episodes from a Kaggle simulations competition. Replays are selected daily, ranked by average agent rating, and capped at 20 GiB per day. See manifest.csv for the list of included episodes and their scores. [read](https://www.kaggle.com/datasets/kaggle/pokemon-tcg-ai-battle-episodes-2026-07-26)
>  This dataset simulates transactions from a digital wallet platform similar to popular services like PayTm in India or Khalti in Nepal. It contains 5000 synthetic records of various financial transactions across multiple categories, providing a rich source for analysis of digital payment behaviors and trends.[read](https://www.kaggle.com/datasets/harunrai/digital-wallet-transactions/data)


### arxiv

Trying to reconstruct the future option price (at maturity T) from current observed option prices by running the Black–Scholes equation forward in time. [link](https://arxiv.org/html/2606.12450v1)

Show weather using new probability modelling , [read](https://arxiv.org/html/2607.24596v1)

### cisco blog
Scale. Speed. Trust: Three Imperatives for the AI Era
The AI era is not just about smarter models — it requires a complete redesign of networking, security, and operations. Companies that modernize infrastructure will lead the next wave of innovation.
https://blogs.cisco.com/news/accelerating-the-pace-of-innovation-for-the-ai-era
> 80% of environment impact come during design phase , [read](https://blogs.cisco.com/our-corporate-purpose/sustainability-101-materials-at-the-center-of-sustainability-human-rights-and-business-resilience)
> uh stop micromanage your people eh your hardware, [read](https://blogs.cisco.com/networking/wireless-isnt-magic-its-just-better-when-you-stop-micromanaging-your-network)
> I have been closely associated w/ IB  vs Ethernet since early VMware days. While the appeal of low latency aspect of IB is there, Ethernet has always gotten better overtime, and better at solving problems at scale. Especially with concepts around MRC, etc, it can show some real power.  IB keeps introducing things that existing protocols have solved for many years. I am not anti-IB or any, just stating the simpification that ethernet offers. Having said, I haven't been looking at this space in recent times, so more to learn. [read](https://blogs.cisco.com/datacenter/scaling-the-future-why-ethernet-is-the-backbone-of-ai-supercomputing)
> Expand Cisco Secure AI Factory new rack scale and high-density compute options, including support for NVIDIA Vera Rubin NVL72 and NVIDIA HGX Rubin NVL8 [here](https://blogs.cisco.com/news/new-cisco-secure-ai-factory-with-nvidia-built-for-rack-scale-era)


### science daily
> sitting for 8 hours without interuption can cause cancer [here](https://www.sciencedaily.com/releases/2026/09/260901070548.htm)  | 
> broken heart syndrome more highlikely to postmonopause women [here](https://www.sciencedaily.com/releases/2026/09/260901070518.htm) | 
> Stroke damages tissue → a cavity remains → researchers place a porous scaffold there → cells can enter the scaffold → the scaffold helps organize the repair process.[here](https://www.sciencedaily.com/releases/2026/09/260902234512.htm) [ai](https://chatgpt.com/c/6a9a4fb5-bcf4-83ec-98aa-9b123b380674) | 
> not yet evidence that plasmalogens reverse aging in humans [here](https://chatgpt.com/share/6a9b69ae-2030-83ec-be03-77f760ba1898?ogimg=plain)
> microbiome kat perut laju berjangkit [here](
https://www.sciencedaily.com/releases/2026/09/260906170129.htm)
> AI predict ur relationship but with limitations [here](https://www.sciencedaily.com/releases/2026/09/260906170140.html)
> Using atomic force microscopy Scientist able to watch two DNA strands zipping together for the first time . DNA carries a negative electrical charge. Because objects with the same charge normally push away from each other, DNA molecules might be expected to repel one another. Yet inside living cells, DNA must sometimes come into close contact and recognize matching sequences [here](https://www.sciencedaily.com/releases/2026/09/260909231717.htm)
> cat poop help fight cancer [2014](https://www.sciencedaily.com/releases/2014/07/140715095515.htm)
> caffein walaupun kacau tidur (ikut case), caffein also kacau waktu tgh tidur, buatkan brain wave lagi slow untuk semua orang [here](https://www.sciencedaily.com/releases/2026/09/260922005719.htm)

## nvidia blog
> nvidia to acquire huggingface [here](https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/) |
> nvidia plan to make faster local model solutions for Hermes Agent, OpenClaw and Perplexity, since local modal is slow [here](https://blogs.nvidia.com/blog/local-ai-ifa-next-gen-agents-nv-pair-rtx-spark/) | 


### git, docker, uv
> you can zip your commit [git archive](https://git-scm.com/docs/git-archive)
> you can check your config [git config](https://git-scm.com/docs/git-config) and unset your typo config for example git config --unset --global user.emal"
> you can git clone --filter=blob:none to not download blob file and use [git backfil](https://git-scm.com/docs/git-backfill) to safely install back the missing blob
> git notes add -m "Tested REE calculation interface on Surface Pro 7. Verified patient input and prediction history."

> you can view resource usage with `docker container stats`
> you can view network known to Docker Engine with `docker network ls`
> Avoid production Dockerfiles like:

RUN apt update
RUN apt install curl
RUN apt install vim
RUN apt install git

The more stuff you put inside the runtime image, the larger the attack surface becomes.

Docker's hardened images intentionally remove things such as shells, package managers, compilers and debugging tools from production variants. Thats why multi stage deployments is important
```mermaid
flowchart TD
    subgraph BUILD["BUILD IMAGE"]
        B1["Compiler"]
        B2["pip"]
        B3["Build Dependencies"]
        B4["Development Tools"]

        B1 --> APP["Application"]
        B2 --> APP
        B3 --> APP
        B4 --> APP
    end

    APP --> RUNTIME

    subgraph RUNTIME["RUNTIME IMAGE"]
        R1["Application"]
        R2["Required Libraries"]
        R3["Nothing Unnecessary"]
    end

    RUNTIME:::runtime

    classDef runtime fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

```
docker dhi is a Docker CLI for managing Docker Hardened Images (DHI).


> you can keep your auth using `uv auth login google.com` and check the contents here `Get-Content "$env:APPDATA\uv\credentials\credentials.toml"`
> uv tree displays your project's dependency tree
> uv cheatlist , [read](https://mathspp.com/blog/uv-cheatsheet)
>

## TODAY (12/9)
>  12/9/2025 2025 More than 300 South Koreans detained by an immigration raid at a Hyundai plant in Georgia, United States, arrive home in South Korea, sparking national outrage over investing in the US  [here](https://www.onthisday.com/today/events.php)
> Nilai, NEGERI SEMBILAN 70 Moderate [here](https://eqms.doe.gov.my/APIMS/main)
> No rain at all , only cloudy in the morning [here](https://www.met.gov.my/en/forecast/weather/district/)

## Local

PS C:\Users\fadzw> $computer = Get-ComputerInfo
PS C:\Users\fadzw>
PS C:\Users\fadzw> [PSCustomObject]@{
>>     Manufacturer = $computer.CsSystemManufacturer
>>     Model        = $computer.CsSystemProductName
>>     CPU          = ($computer.CsProcessors | Select-Object -First 1).Name
>>     RAM_GB       = [math]::Round($computer.CsTotalPhysicalMemory / 1GB, 2)
>>     OS           = $computer.WindowsProductName
>>     OSVersion    = $computer.WindowsVersion
>>     Build        = $computer.OsBuildNumber
>> }


Manufacturer :
Model        :
CPU          : AMD Ryzen 5 7535HS with Radeon Graphics
RAM_GB       : 15.21
OS           : Windows 10 Home Single Language
OSVersion    : 2009
Build        : 26200


### ☁️ Cloud Platforms

- **[Kaggle](https://www.kaggle.com/) — Free Tier**
  - Hosted Jupyter Notebook environment
  - 4 CPU cores
  - 30 GB RAM
  - Optional NVIDIA Tesla P100 / Tesla T4 GPU
  - Free GPU and TPU usage subject to platform limits
  - [Technical Specifications](https://www.kaggle.com/docs/notebooks#technical-specifications)
 

check ctftime latest ctf with this `curl -sL -A "Mozilla/5.0" "https://ctftime.org/api/v1/events/?limit=10&start=$(date +%s)" | jq -r '.[] | "\(.title) | \(.start) | \(.format) | \(.url)"'`

check weather with this `curl.exe "https://wttr.in/Kuala+Lumpur"` or plan ur haj idk `curl.exe "https://wttr.in/Mecca"`

check your friend in sprm list `curl.exe -sL "https://www.sprm.gov.my/index.php?id=21&page_id=96" | Select-String -Pattern "Thu Zar Myint" -Context 5,10` . sometime i wanna check for price for drill in mr diy `curl -sL -A "Mozilla/5.0" "https://mrdiy.com.my/search?q=drill" | grep -oiE '.{0,80}(RM[0-9]+(\.[0-9]{2})?).{0,80}' | head
` idk i only knoews SPUS `curl -s -A "Mozilla/5.0" "https://query1.finance.yahoo.com/v8/finance/chart/SPUS?interval=1m&range=1d" | jq -r '"SPUS: $" + (.chart.result[0].meta.regularMarketPrice|tostring)'`
