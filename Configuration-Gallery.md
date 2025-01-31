This page contains sample prompts that incorporate VectorCode with different LLMs. You may either use these directly or modify them to fit your need. If you successfully get VectorCode working with a model that is not listed here, feel free to contribute!

# [`Qwen2.5-Coder`](https://huggingface.co/collections/Qwen/qwen25-coder-66eaa22e6f99801bf65b0c2f)
```lua
prompt = function(pref, suff)
  local prompt_message = ""
  local cache_result = vectorcode_cacher.query_from_cache(0)
  for _, file in ipairs(cache_result) do
    prompt_message = "<|file_sep|>" .. file.path .. "\n" .. file.document
  end
  return prompt_message
    .. "<|fim_prefix|>"
    .. pref
    .. "<|fim_suffix|>"
    .. suff
    .. "<|fim_middle|>"
end
```