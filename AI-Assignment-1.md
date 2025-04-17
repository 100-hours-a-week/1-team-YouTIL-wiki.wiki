# 단계 1: 모델 API 설계

[1팀 api 명세 Template 구글 독스](https://docs.google.com/spreadsheets/d/1rRXZYbQd_aPK2ijTWzdA6RsStcZJAy0ZxAd9_azm_j0/edit?gid=1878554884#gid=1878554884)

<h3>📍Github Commit 데이터 기반 Til 생성 API</h3>
<ul>
<li>
<p>엔드포인트: <code>POST/user/til_generate</code></p>

스키마 항목 | Type
-- | --
email | String
date | String
repo | String
files | List
filepath | String
latest_code | String
patches | List
commit_message | String
patch | String


</li>
</ul>
<!-- notionvc: 7981837a-4f2a-4eda-8cdd-01c365ab9dca -->

- JSON body
    
    ```json
    {
      "email": "a01088415234@gmail.com",
      "date": "2025-04-14"
      "repo": "Translator_Practice",
      "files": [
        {
          "filepath": "main.py",
          "latest_code": "import pandas as pd\nimport numpy as np\nimport torch\nimport torch.nn as nn\nimport torch.optim as optim\nfrom torch.optim....",
          "patches": [
            {
              "commit_message": "Add files via upload",
              "patch": "@@ -0,0 +1,135 @@\n+import pandas as pd\n+import numpy as np\n+import torch\n+import torch.nn as nn\n+import torch.optim as optim\n+from torch.optim.lr_scheduler import CosineAnnealingWarmRestarts\n+\n+from Transformer import *\n+from transformers import MarianMTModel, MarianTokenizer # MT:..."
            }
    						      ]
        },
        {
          "filepath": "Train.py",
          "latest_code": "import torch\nimport math\...",
          "patches": [
            {
              "commit_message": "Train, Test Update, Complete",
              "patch": "@@ -1,112 +1,121 @@\n import torch\n import math\n-# from transformers import Token\n import matplotlib.pyplot as plt\n from tqdm import tqdm\n \n+class NoamScheduler:\n+    def __init__(self, optimizer, d_model, warmup_steps, LR_scale = 1):\n+ ..."
            }
    						      ]
    		 }
    }
    ```

<h3>2. 당일 Til 기반 모의 면접 질문지 생성 API</h3>
<ul>
<li>
<p>엔드 포인트: <code>POST/user/interview_generate</code></p>

스키마 항목 | 타입 | 설명
-- | -- | --
email | String | 사용자의 github 이메일 주소
date | String | 요청 날짜 (예: 2025-04-10)
difficulty | String | 난이도 (상, 중, 하) 택1
til | String | 사용자 학습 내용 (Today I Learned)


</li>
<li>
<p>JSON body</p>
<pre><code class="language-json">{
    &quot;email&quot;: &quot;test@gmail.com&quot;,
    &quot;date&quot;: &quot;2025-04-11&quot;,
    &quot;difficulty&quot;: &quot;중&quot;
    &quot;til&quot;: &quot;오늘은 FastAPI에서 POST 요청 처리 방식을 학습했고, Pydantic으로 요청 데이터를 검증하는 로직을 적용했다.&quot;,
}
</code></pre>
</li>
</ul>
<!-- notionvc: af6de84d-f81d-462f-87f6-a4c4fd74c652 -->
