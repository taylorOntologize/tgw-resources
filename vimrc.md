" Relative line numbers
set number
set relativenumber

" Dracula Pro theme
if v:version < 802
    packadd! dracula_pro
endif
syntax enable
let g:dracula_colorterm = 0
runtime pack/themes/start/dracula_pro/autoload/dracula_pro.vim
colorscheme dracula_pro_morbius

" File type detection
filetype plugin indent on
