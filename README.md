mkdir -p ~/bin && \
rm -rf /tmp/rus-bible && \
git clone https://github.com/KaksoispisteX-DDD/rus-bible.git /tmp/rus-bible && \
cp /tmp/rus-bible/rus-bible/rus /tmp/rus-bible/rus-bible/bible_ru.txt ~/bin/ && \
sed -i 's|^BIBLE=.*|BIBLE="$(dirname "$0")/bible_ru.txt"|' ~/bin/rus && \
chmod +x ~/bin/rus && \
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc && \
rm -rf /tmp/rus-bible && \
echo "Installation complete. Test with: rus books"

вот эту поебень в терминал копируй 
