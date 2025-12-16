# octocat.github.io
tupian
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI图片生成提示词工具</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #6d5dfc;
            --primary-dark: #5b4de0;
            --secondary: #8a4fff;
            --light: #f8f9fa;
            --dark: #343a40;
            --gray: #6c757d;
            --gray-light: #e9ecef;
            --success: #28a745;
            --warning: #ffc107;
            --danger: #dc3545;
            --border-radius: 10px;
            --box-shadow: 0 5px 15px rgba(0,0,0,0.08);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7ff;
            color: var(--dark);
            line-height: 1.6;
            padding: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
        }
        
        @media (max-width: 1024px) {
            .container {
                grid-template-columns: 1fr;
            }
        }
        
        header {
            grid-column: 1 / -1;
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        
        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        
        .card {
            background: white;
            border-radius: var(--border-radius);
            padding: 25px;
            box-shadow: var(--box-shadow);
            margin-bottom: 25px;
        }
        
        .card-title {
            font-size: 1.5rem;
            margin-bottom: 20px;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .card-title i {
            color: var(--secondary);
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
        }
        
        textarea, select, input {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid var(--gray-light);
            border-radius: 8px;
            font-size: 1rem;
            transition: all 0.3s;
        }
        
        textarea {
            min-height: 120px;
            resize: vertical;
            font-family: 'Courier New', monospace;
        }
        
        textarea:focus, select:focus, input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(109, 93, 252, 0.2);
        }
        
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 24px;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .btn:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
        }
        
        .btn i {
            font-size: 1.1rem;
        }
        
        .btn-secondary {
            background-color: var(--gray);
        }
        
        .btn-secondary:hover {
            background-color: #5a6268;
        }
        
        .btn-success {
            background-color: var(--success);
        }
        
        .btn-success:hover {
            background-color: #218838;
        }
        
        .btn-full {
            width: 100%;
        }
        
        .btn-group {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
        
        .style-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }
        
        .style-card {
            border: 2px solid var(--gray-light);
            border-radius: 8px;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .style-card:hover {
            border-color: var(--primary);
            transform: scale(1.03);
        }
        
        .style-card.selected {
            border-color: var(--primary);
            background-color: rgba(109, 93, 252, 0.05);
        }
        
        .style-icon {
            font-size: 1.8rem;
            margin-bottom: 10px;
            color: var(--primary);
        }
        
        .slider-container {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-top: 10px;
        }
        
        .slider-value {
            min-width: 40px;
            font-weight: 600;
            color: var(--primary);
        }
        
        .slider {
            flex: 1;
            height: 8px;
            -webkit-appearance: none;
            appearance: none;
            background: var(--gray-light);
            border-radius: 4px;
            outline: none;
        }
        
        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 22px;
            height: 22px;
            border-radius: 50%;
            background: var(--primary);
            cursor: pointer;
        }
        
        .params-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 15px;
        }
        
        .prompt-output {
            background-color: #f8f9fa;
            border: 2px solid var(--gray-light);
            border-radius: 8px;
            padding: 20px;
            margin-top: 15px;
            font-family: 'Courier New', monospace;
            white-space: pre-wrap;
            word-break: break-word;
            max-height: 300px;
            overflow-y: auto;
        }
        
        .prompt-output strong {
            color: var(--primary);
        }
        
        .history-list {
            list-style: none;
            max-height: 300px;
            overflow-y: auto;
            margin-top: 15px;
        }
        
        .history-item {
            padding: 12px 15px;
            border-bottom: 1px solid var(--gray-light);
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .history-item:hover {
            background-color: rgba(109, 93, 252, 0.05);
        }
        
        .history-item:last-child {
            border-bottom: none;
        }
        
        .history-prompt {
            font-weight: 600;
            margin-bottom: 5px;
            color: var(--dark);
        }
        
        .history-date {
            font-size: 0.9rem;
            color: var(--gray);
        }
        
        .notification {
            position: fixed;
            bottom: 20px;
            right: 20px;
            padding: 15px 20px;
            background-color: var(--success);
            color: white;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            display: flex;
            align-items: center;
            gap: 10px;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.3s;
            z-index: 1000;
        }
        
        .notification.show {
            opacity: 1;
            transform: translateY(0);
        }
        
        .footer {
            grid-column: 1 / -1;
            text-align: center;
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid var(--gray-light);
            color: var(--gray);
            font-size: 0.9rem;
        }
        
        .tips {
            background-color: #fff9e6;
            border-left: 4px solid var(--warning);
            padding: 15px;
            margin-top: 20px;
            border-radius: 0 8px 8px 0;
        }
        
        .tips-title {
            font-weight: 600;
            margin-bottom: 5px;
            color: #856404;
        }
        
        .tag {
            display: inline-block;
            background-color: var(--gray-light);
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.85rem;
            margin-right: 8px;
            margin-bottom: 8px;
        }
        
        .tag:hover {
            background-color: #dae0e5;
            cursor: pointer;
        }
        
        .tag.selected {
            background-color: var(--primary);
            color: white;
        }
        
        .examples {
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <header>
        <h1><i class="fas fa-robot"></i> AI图片生成提示词工具</h1>
        <p class="subtitle">将您的创意转化为高质量的AI图像生成提示词</p>
    </header>
    
    <div class="container">
        <!-- 左侧面板 -->
        <div class="left-panel">
            <!-- 提示词生成器 -->
            <div class="card">
                <h2 class="card-title"><i class="fas fa-magic"></i> 提示词生成器</h2>
                <div class="form-group">
                    <label for="basic-idea">描述您的想法：</label>
                    <textarea id="basic-idea" placeholder="例如：一只猫坐在窗台上，窗外是星空...">一只熊猫在竹林里练习功夫，周围有飘落的竹叶</textarea>
                </div>
                
                <div class="form-group">
                    <label>添加细节（可选）：</label>
                    <div class="examples">
                        <span class="tag">高清画质</span>
                        <span class="tag">电影灯光</span>
                        <span class="tag">细节丰富</span>
                        <span class="tag">8K分辨率</span>
                        <span class="tag">景深效果</span>
                        <span class="tag">动态姿势</span>
                    </div>
                </div>
                
                <button id="generate-btn" class="btn btn-full">
                    <i class="fas fa-bolt"></i> 生成提示词
                </button>
            </div>
            
            <!-- 风格选择器 -->
            <div class="card">
                <h2 class="card-title"><i class="fas fa-palette"></i> 艺术风格</h2>
                <div class="style-grid">
                    <div class="style-card selected" data-style="realistic">
                        <div class="style-icon"><i class="fas fa-camera"></i></div>
                        <div>写实风格</div>
                    </div>
                    <div class="style-card" data-style="anime">
                        <div class="style-icon"><i class="fas fa-gamepad"></i></div>
                        <div>动漫风格</div>
                    </div>
                    <div class="style-card" data-style="oil-painting">
                        <div class="style-icon"><i class="fas fa-paint-brush"></i></div>
                        <div>油画风格</div>
                    </div>
                    <div class="style-card" data-style="digital-art">
                        <div class="style-icon"><i class="fas fa-laptop"></i></div>
                        <div>数字艺术</div>
                    </div>
                    <div class="style-card" data-style="watercolor">
                        <div class="style-icon"><i class="fas fa-water"></i></div>
                        <div>水彩风格</div>
                    </div>
                    <div class="style-card" data-style="pixel-art">
                        <div class="style-icon"><i class="fas fa-th-large"></i></div>
                        <div>像素艺术</div>
                    </div>
                </div>
            </div>
            
            <!-- 参数调节器 -->
            <div class="card">
                <h2 class="card-title"><i class="fas fa-sliders-h"></i> 生成参数</h2>
                <div class="params-grid">
                    <div class="form-group">
                        <label for="quality">质量: <span id="quality-value" class="slider-value">8</span></label>
                        <div class="slider-container">
                            <input type="range" min="1" max="10" value="8" class="slider" id="quality">
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="creativity">创意度: <span id="creativity-value" class="slider-value">7</span></label>
                        <div class="slider-container">
                            <input type="range" min="1" max="10" value="7" class="slider" id="creativity">
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="details">细节度: <span id="details-value" class="slider-value">9</span></label>
                        <div class="slider-container">
                            <input type="range" min="1" max="10" value="9" class="slider" id="details">
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="lighting">灯光效果: <span id="lighting-value" class="slider-value">6</span></label>
                        <div class="slider-container">
                            <input type="range" min="1" max="10" value="6" class="slider" id="lighting">
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- 右侧面板 -->
        <div class="right-panel">
            <!-- 提示词优化器 -->
            <div class="card">
                <h2 class="card-title"><i class="fas fa-wand-magic-sparkles"></i> 提示词优化器</h2>
                <div class="form-group">
                    <label for="prompt-input">输入或编辑您的提示词：</label>
                    <textarea id="prompt-input" placeholder="在此输入或编辑您的提示词..."></textarea>
                </div>
                
                <div class="btn-group">
                    <button id="optimize-btn" class="btn">
                        <i class="fas fa-sparkles"></i> 优化提示词
                    </button>
                    <button id="copy-btn" class="btn btn-success">
                        <i class="far fa-copy"></i> 复制提示词
                    </button>
                </div>
                
                <div class="tips">
                    <div class="tips-title">提示词优化技巧：</div>
                    <ul>
                        <li>使用具体形容词：如"史诗般的"、"空灵的"、"细致的"</li>
                        <li>指定艺术风格：如"梵高风格"、"赛博朋克"、"吉卜力工作室"</li>
                        <li>添加技术术语：如"8K分辨率"、"全局照明"、"景深效果"</li>
                    </ul>
                </div>
            </div>
            
            <!-- 生成的提示词 -->
            <div class="card">
                <h2 class="card-title"><i class="fas fa-scroll"></i> 生成的提示词</h2>
                <div id="prompt-output" class="prompt-output">
                    等待生成提示词...
                </div>
                
                <div class="btn-group">
                    <button id="use-for-optimize" class="btn btn-secondary">
                        <i class="fas fa-edit"></i> 用于优化
                    </button>
                    <button id="save-prompt" class="btn">
                        <i class="far fa-save"></i> 保存到历史
                    </button>
                </div>
            </div>
            
            <!-- 历史记录 -->
            <div class="card">
                <h2 class="card-title"><i class="fas fa-history"></i> 历史记录</h2>
                <div id="history-list" class="history-list">
                    <!-- 历史记录将通过JavaScript动态添加 -->
                </div>
                <button id="clear-history" class="btn btn-secondary btn-full">
                    <i class="fas fa-trash"></i> 清除历史记录
                </button>
            </div>
        </div>
    </div>
    
    <div class="footer">
        <p>AI图片生成提示词工具 &copy; 2023 | 适用于Stable Diffusion, Midjourney, DALL-E等AI图像生成模型</p>
    </div>
    
    <div id="notification" class="notification">
        <i class="fas fa-check-circle"></i>
        <span>提示词已复制到剪贴板！</span>
    </div>

    <script>
        // 初始化变量
        let selectedStyle = 'realistic';
        let history = JSON.parse(localStorage.getItem('promptHistory')) || [];
        
        // DOM元素
        const basicIdeaInput = document.getElementById('basic-idea');
        const generateBtn = document.getElementById('generate-btn');
        const styleCards = document.querySelectorAll('.style-card');
        const promptInput = document.getElementById('prompt-input');
        const promptOutput = document.getElementById('prompt-output');
        const optimizeBtn = document.getElementById('optimize-btn');
        const copyBtn = document.getElementById('copy-btn');
        const useForOptimizeBtn = document.getElementById('use-for-optimize');
        const savePromptBtn = document.getElementById('save-prompt');
        const historyList = document.getElementById('history-list');
        const clearHistoryBtn = document.getElementById('clear-history');
        const notification = document.getElementById('notification');
        
        // 示例提示词标签
        const detailTags = document.querySelectorAll('.tag');
        
        // 滑块元素
        const qualitySlider = document.getElementById('quality');
        const creativitySlider = document.getElementById('creativity');
        const detailsSlider = document.getElementById('details');
        const lightingSlider = document.getElementById('lighting');
        
        // 滑块值显示元素
        const qualityValue = document.getElementById('quality-value');
        const creativityValue = document.getElementById('creativity-value');
        const detailsValue = document.getElementById('details-value');
        const lightingValue = document.getElementById('lighting-value');
        
        // 初始化函数
        function init() {
            // 加载历史记录
            loadHistory();
            
            // 初始化滑块事件
            initSliders();
            
            // 初始化示例标签点击事件
            initDetailTags();
            
            // 初始化样式选择器
            initStyleSelector();
            
            // 初始化按钮事件
            initButtonEvents();
            
            // 生成初始提示词
            generatePrompt();
        }
        
        // 初始化滑块事件
        function initSliders() {
            qualitySlider.addEventListener('input', function() {
                qualityValue.textContent = this.value;
            });
            
            creativitySlider.addEventListener('input', function() {
                creativityValue.textContent = this.value;
            });
            
            detailsSlider.addEventListener('input', function() {
                detailsValue.textContent = this.value;
            });
            
            lightingSlider.addEventListener('input', function() {
                lightingValue.textContent = this.value;
            });
        }
        
        // 初始化示例标签点击事件
        function initDetailTags() {
            detailTags.forEach(tag => {
                tag.addEventListener('click', function() {
                    // 切换选中状态
                    this.classList.toggle('selected');
                    
                    // 如果是示例标签，点击时将其文本添加到提示词中
                    if (this.parentElement.classList.contains('examples')) {
                        const tagText = this.textContent;
                        let currentIdea = basicIdeaInput.value.trim();
                        
                        // 如果标签未被选中，添加它
                        if (this.classList.contains('selected')) {
                            if (currentIdea && !currentIdea.endsWith(',')) {
                                currentIdea += ', ';
                            }
                            basicIdeaInput.value = currentIdea + tagText;
                        } else {
                            // 如果标签被取消选中，从提示词中移除它
                            const regex = new RegExp(',?\\s*' + tagText + ',?\\s*', 'g');
                            basicIdeaInput.value = currentIdea.replace(regex, ', ').replace(/,\s*$/, '').replace(/^\s*,\s*/, '');
                        }
                    }
                });
            });
        }
        
        // 初始化样式选择器
        function initStyleSelector() {
            styleCards.forEach(card => {
                card.addEventListener('click', function() {
                    // 移除所有卡片的选中状态
                    styleCards.forEach(c => c.classList.remove('selected'));
                    
                    // 为当前卡片添加选中状态
                    this.classList.add('selected');
                    
                    // 更新选中的样式
                    selectedStyle = this.getAttribute('data-style');
                    
                    // 重新生成提示词
                    generatePrompt();
                });
            });
        }
        
        // 初始化按钮事件
        function initButtonEvents() {
            // 生成提示词按钮
            generateBtn.addEventListener('click', generatePrompt);
            
            // 优化提示词按钮
            optimizeBtn.addEventListener('click', optimizePrompt);
            
            // 复制提示词按钮
            copyBtn.addEventListener('click', copyPrompt);
            
            // 使用生成的提示词进行优化
            useForOptimizeBtn.addEventListener('click', function() {
                promptInput.value = promptOutput.textContent;
            });
            
            // 保存提示词按钮
            savePromptBtn.addEventListener('click', savePromptToHistory);
            
            // 清除历史记录按钮
            clearHistoryBtn.addEventListener('click', clearHistory);
        }
        
        // 生成提示词函数
        function generatePrompt() {
            const basicIdea = basicIdeaInput.value.trim();
            if (!basicIdea) {
                showNotification('请输入您的创意想法！', 'warning');
                return;
            }
            
            // 获取参数值
            const quality = parseInt(qualitySlider.value);
            const creativity = parseInt(creativitySlider.value);
            const details = parseInt(detailsSlider.value);
            const lighting = parseInt(lightingSlider.value);
            
            // 根据参数生成修饰词
            const qualityModifiers = getQualityModifiers(quality);
            const creativityModifiers = getCreativityModifiers(creativity);
            const detailModifiers = getDetailModifiers(details);
            const lightingModifiers = getLightingModifiers(lighting);
            
            // 获取样式修饰词
            const styleModifiers = getStyleModifiers(selectedStyle);
            
            // 构建提示词
            let prompt = `${basicIdea}, ${styleModifiers}, ${qualityModifiers}, ${detailModifiers}, ${lightingModifiers}, ${creativityModifiers}`;
            
            // 清理多余的逗号
            prompt = prompt.replace(/,+/g, ',').replace(/,(\s*)$/, '').replace(/^\s*,/, '');
            
            // 显示生成的提示词
            promptOutput.innerHTML = formatPrompt(prompt);
            
            // 自动填充到优化器输入框
            promptInput.value = prompt;
        }
        
        // 优化提示词函数
        function optimizePrompt() {
            let prompt = promptInput.value.trim();
            if (!prompt) {
                showNotification('请输入要优化的提示词！', 'warning');
                return;
            }
            
            // 获取优化参数
            const quality = parseInt(qualitySlider.value);
            const creativity = parseInt(creativitySlider.value);
            const details = parseInt(detailsSlider.value);
            
            // 根据参数添加优化修饰词
            if (quality > 7) {
                prompt += ", 大师级作品, 专业摄影";
            }
            
            if (creativity > 7) {
                prompt += ", 富有想象力, 独特构图";
            }
            
            if (details > 7) {
                prompt += ", 高度细节, 精致纹理";
            }
            
            // 添加样式修饰词
            prompt += ", " + getStyleModifiers(selectedStyle);
            
            // 清理多余的逗号
            prompt = prompt.replace(/,+/g, ',').replace(/,(\s*)$/, '').replace(/^\s*,/, '');
            
            // 显示优化的提示词
            promptOutput.innerHTML = formatPrompt(prompt);
            
            // 更新输入框
            promptInput.value = prompt;
            
            showNotification('提示词已优化！', 'success');
        }
        
        // 获取质量修饰词
        function getQualityModifiers(quality) {
            if (quality >= 9) return "超高画质, 8K分辨率, 专业摄影";
            if (quality >= 7) return "高画质, 4K分辨率, 精细细节";
            if (quality >= 5) return "中等画质, 清晰图像";
            return "基础画质";
        }
        
        // 获取创意度修饰词
        function getCreativityModifiers(creativity) {
            if (creativity >= 9) return "超现实, 梦幻般, 艺术性极强";
            if (creativity >= 7) return "富有创意, 独特视角, 艺术感";
            if (creativity >= 5) return "适度创意, 有趣构图";
            return "传统构图";
        }
        
        // 获取细节度修饰词
        function getDetailModifiers(details) {
            if (details >= 9) return "极致细节, 复杂纹理, 微观细节";
            if (details >= 7) return "高度细节, 精致纹理, 丰富层次";
            if (details >= 5) return "中等细节, 清晰纹理";
            return "简约风格";
        }
        
        // 获取灯光效果修饰词
        function getLightingModifiers(lighting) {
            if (lighting >= 9) return "戏剧性灯光, 体积光, 电影照明";
            if (lighting >= 7) return "动态光照, 柔和阴影, 黄金时刻";
            if (lighting >= 5) return "自然光照, 均衡亮度";
            return "均匀照明";
        }
        
        // 获取样式修饰词
        function getStyleModifiers(style) {
            const styleMap = {
                'realistic': '照片级真实感, 超逼真, 真实摄影',
                'anime': '动漫风格, 日本动画, 吉卜力工作室风格',
                'oil-painting': '油画风格, 厚涂技法, 印象派',
                'digital-art': '数字艺术, 概念艺术, 插画风格',
                'watercolor': '水彩画风格, 透明感, 柔和色调',
                'pixel-art': '像素艺术, 复古游戏风格, 8-bit'
            };
            
            return styleMap[style] || styleMap.realistic;
        }
        
        // 格式化提示词，突出显示关键词
        function formatPrompt(prompt) {
            // 定义关键词
            const keywords = [
                '高清', '高画质', '8K', '4K', '照片级', '超逼真', '真实摄影',
                '动漫', '动画', '吉卜力', '油画', '水彩', '像素',
                '细节', '纹理', '复杂', '精致', '丰富',
                '灯光', '光照', '照明', '阴影', '体积光',
                '大师级', '专业', '艺术', '创意', '独特', '超现实'
            ];
            
            let formattedPrompt = prompt;
            
            // 为每个关键词添加样式
            keywords.forEach(keyword => {
                const regex = new RegExp(`(${keyword})`, 'gi');
                formattedPrompt = formattedPrompt.replace(regex, '<strong>$1</strong>');
            });
            
            return formattedPrompt;
        }
        
        // 复制提示词到剪贴板
        function copyPrompt() {
            const promptText = promptOutput.textContent;
            
            navigator.clipboard.writeText(promptText).then(() => {
                showNotification('提示词已复制到剪贴板！', 'success');
            }).catch(err => {
                console.error('复制失败: ', err);
                showNotification('复制失败，请手动复制', 'danger');
            });
        }
        
        // 保存提示词到历史记录
        function savePromptToHistory() {
            const promptText = promptOutput.textContent;
            
            if (!promptText || promptText === '等待生成提示词...') {
                showNotification('没有可保存的提示词！', 'warning');
                return;
            }
            
            // 创建历史记录项
            const historyItem = {
                id: Date.now(),
                prompt: promptText,
                date: new Date().toLocaleString('zh-CN'),
                style: selectedStyle
            };
            
            // 添加到历史记录数组
            history.unshift(historyItem);
            
            // 限制历史记录数量
            if (history.length > 20) {
                history = history.slice(0, 20);
            }
            
            // 保存到本地存储
            localStorage.setItem('promptHistory', JSON.stringify(history));
            
            // 重新加载历史记录
            loadHistory();
            
            showNotification('提示词已保存到历史记录！', 'success');
        }
        
        // 加载历史记录
        function loadHistory() {
            historyList.innerHTML = '';
            
            if (history.length === 0) {
                historyList.innerHTML = '<li class="history-item"><div class="history-prompt">暂无历史记录</div></li>';
                return;
            }
            
            history.forEach(item => {
                const li = document.createElement('li');
                li.className = 'history-item';
                li.innerHTML = `
                    <div class="history-prompt">${item.prompt.substring(0, 80)}${item.prompt.length > 80 ? '...' : ''}</div>
                    <div class="history-date">${item.date} | ${item.style}</div>
                `;
                
                li.addEventListener('click', () => {
                    promptInput.value = item.prompt;
                    promptOutput.innerHTML = formatPrompt(item.prompt);
                    
                    // 查找对应的样式卡片并选中
                    styleCards.forEach(card => {
                        if (card.getAttribute('data-style') === item.style) {
                            styleCards.forEach(c => c.classList.remove('selected'));
                            card.classList.add('selected');
                            selectedStyle = item.style;
                        }
                    });
                    
                    showNotification('已加载历史提示词', 'success');
                });
                
                historyList.appendChild(li);
            });
        }
        
        // 清除历史记录
        function clearHistory() {
            if (history.length === 0) {
                showNotification('历史记录已为空！', 'warning');
                return;
            }
            
            if (confirm('确定要清除所有历史记录吗？')) {
                history = [];
                localStorage.removeItem('promptHistory');
                loadHistory();
                showNotification('历史记录已清除！', 'success');
            }
        }
        
        // 显示通知
        function showNotification(message, type = 'success') {
            // 设置通知内容
            notification.querySelector('span').textContent = message;
            
            // 设置通知类型
            notification.className = 'notification';
            notification.classList.add(type);
            
            // 显示通知
            notification.classList.add('show');
            
            // 3秒后隐藏通知
            setTimeout(() => {
                notification.classList.remove('show');
            }, 3000);
        }
        
        // 页面加载完成后初始化
        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
```
