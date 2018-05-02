1. `svn checkout https://svn.code.sf.net/p/drgarbagetools/code/trunk drgarbagetools-code`
2. Установить Eclipse
3. Открыть скачанную папку идеей (без всяких импортов)
4. Открыть Project structure и добавить новую глобальную либу с именем `ECLIPSE`, путь к либе -- `/usr/lib/eclipse/plugins` (ну или куда там у вас eclipse установился
5. Там же заимпортировать пакеты `asm.src`, `bytecodevisualizer`, `core` (при импорте указывайте путь к файлу `.project`, обратите внимание, что он скрытый)
6. Осталось добавить эти модули `acm` и `core` в зависимости к визуализатору
7. Победа, красного кода почти не осталось