# Файл с настройками Neovim (v9.0+)

Основной файл конфигурации для Neovim находится по пути `~/.config/nvim/init.lua` (Lua) или `~/.config/nvim/init.vim` (Vimscript). Рекомендуется использовать Lua. Ниже приведены основные настройки с примерами.

## Базовые настройки
```lua
-- Установка лидера (префикса для горячих клавиш) в пробел
vim.g.mapleader = " "

-- Включение подсветки синтаксиса
vim.cmd('syntax on')

-- Включение нумерации строк
vim.opt.number = true
-- Включение относительной нумерации строк (удобно для навигации)
vim.opt.relativenumber = true

-- Отключение своп-файлов (файлов восстановления)
vim.opt.swapfile = false
-- Отключение создания резервных копий
vim.opt.backup = false

-- Включение отступов, основанных на предыдущей строке
vim.opt.autoindent = true
vim.opt.smartindent = true

-- Использование системного буфера обмена
vim.opt.clipboard = 'unnamedplus'

-- Настройка табуляции: 2 пробела вместо символа табуляции
vim.opt.tabstop = 2
vim.opt.shiftwidth = 2
vim.opt.expandtab = true

-- Автоматическое перечитывание файла, если он был изменён извне
vim.opt.autoread = true

-- Подсветка текущей строки
vim.opt.cursorline = true

-- Всегда показывать строку статуса
vim.opt.laststatus = 2

-- Показывать незавершённые команды в статусной строке
vim.opt.showcmd = true

-- Включение поиска без учёта регистра, пока не введён заглавный символ
vim.opt.ignorecase = true
vim.opt.smartcase = true

-- Инкрементальный поиск (поиск по мере набора)
vim.opt.incsearch = true

-- Не оборачивать длинные строки
vim.opt.wrap = false

-- Показывать подсказки в автодополнении командной строки
vim.opt.wildmenu = true

-- Настройка истории: запоминать 1000 команд и 1000 поисковых запросов
vim.opt.history = 1000

-- Включение мыши во всех режимах (a - all)
vim.opt.mouse = 'a'

-- Улучшение отрисовки терминала
vim.opt.termguicolors = true

-- Настройка времени ожидания для последовательных команд (например, лидер)
vim.opt.timeoutlen = 500

-- Всегда отображать знак табуляции и пробела в конце (если включено list)
vim.opt.listchars = { tab = '» ', trail = '·', nbsp = '␣' }
-- Включить отображение специальных символов (отключено по умолчанию)
-- vim.opt.list = true
```

## Настройки для конкретных файлов (автокоманды)
```lua
-- Создание группы автокоманд и очистка её (чтобы не дублировать при перезагрузке конфига)
local augroup = vim.api.nvim_create_augroup('MyGroup', { clear = true })

-- Установка табуляции в 4 пробела для файлов Python и C
vim.api.nvim_create_autocmd('FileType', {
  pattern = { 'python', 'c' },
  command = 'set tabstop=4 shiftwidth=4',
  group = augroup
})

-- Автоматическое удаление пробелов в конце строк при сохранении
vim.api.nvim_create_autocmd('BufWritePre', {
  pattern = '*',
  command = [[%s/\s\+$//e]],
  group = augroup
})
```

## Ключевые отображения (Keymaps)
```lua
-- Открыть проводник (NetRW)
vim.keymap.set('n', '<leader>e', vim.cmd.Ex)

-- Перемещение между окнами с помощью Ctrl + hjkl
vim.keymap.set('n', '<C-h>', '<C-w>h')
vim.keymap.set('n', '<C-j>', '<C-w>j')
vim.keymap.set('n', '<C-k>', '<C-w>k')
vim.keymap.set('n', '<C-l>', '<C-w>l')

-- Перемещение выделенных строк в визуальном режиме (K/J)
vim.keymap.set('v', 'K', ":m '<-2<CR>gv=gv")
vim.keymap.set('v', 'J', ":m '>+1<CR>gv=gv")

-- Копирование в системный буфер обмена (лидер + y)
vim.keymap.set({ 'n', 'v' }, '<leader>y', '"+y')
-- Вырезание в системный буфер обмена (лидер + d)
vim.keymap.set({ 'n', 'v' }, '<leader>d', '"+d')

-- Вставка из системного буфера обмена (лидер + p)
vim.keymap.set('n', '<leader>p', '"+p')
vim.keymap.set('n', '<leader>P', '"+P')

-- Поиск и замена слова под курсором (лидер + s)
vim.keymap.set('n', '<leader>s', ':%s/\\<<C-r><C-w>\\>/<C-r><C-w>/gI<Left><Left><Left>')
```

## Настройки для LSP (Language Server Protocol) и автодополнения (для Neovim 0.9+)
```lua
-- Глобальные настройки LSP
vim.api.nvim_set_hl(0, 'NormalFloat', { bg = 'none' })

-- Включение подсветки кода от LSP
vim.api.nvim_set_hl(0, 'LspReferenceText', { underline = true })
vim.api.nvim_set_hl(0, 'LspReferenceRead', { underline = true })
vim.api.nvim_set_hl(0, 'LspReferenceWrite', { underline = true })

-- Автокоманды для LSP
vim.api.nvim_create_autocmd('LspAttach', {
  group = augroup,
  callback = function(args)
    local client = vim.lsp.get_client_by_id(args.data.client_id)
    if client.server_capabilities.hoverProvider then
      -- Включение hover с помощью K
      vim.keymap.set('n', 'K', vim.lsp.buf.hover, { buffer = args.buf })
    end
    if client.server_capabilities.renameProvider then
      -- Переименование с помощью лидер + rn
      vim.keymap.set('n', '<leader>rn', vim.lsp.buf.rename, { buffer = args.buf })
    end
    if client.server_capabilities.codeActionProvider then
      -- Код-действия с помощью лидер + ca
      vim.keymap.set('n', '<leader>ca', vim.lsp.buf.code_action, { buffer = args.buf })
    end
  end,
})
```

