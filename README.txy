import gradio as gr
from gradio_client import Client
from moviepy.editor import VideoFileClip, concatenate_videoclips

# 1. Sinhala AI Chat Function
def chat_ai(user_message):
    if not user_message.strip():
        return "කරුණාකර ප්‍රශ්නයක් ඇතුළත් කරන්න."
    try:
        client = Client("Qwen/Qwen2.5-72B-Instruct")
        system_instructions = "You are a helpful AI assistant. Always respond fluently in Sinhala language."
        response = client.predict(
            query=user_message,
            history=[],
            system_prompt=system_instructions,
            api_name="/model_chat"
        )
        return response[1][0][1]
    except Exception as e:
        return "⚠️ Chat API එකේ ගැටලුවක්. නැවත උත්සාහ කරන්න."

# 2. 4K Photo Generation Function
def generate_photo(prompt):
    if not prompt.strip():
        return None
    try:
        client = Client("black-forest-labs/FLUX.1-schnell")
        result = client.predict(
            prompt=prompt,
            seed=0,
            randomize_seed=True,
            width=1024,
            height=1024,
            num_inference_steps=4,
            api_name="/predict"
        )
        return result[0]
    except Exception as e:
        return None

# 3. AI Video Generation Function
def generate_video(prompt):
    if not prompt.strip():
        return None
    try:
        client = Client("Wan-AI/Wan2.1-T2V-1.3B")
        result = client.predict(
            prompt=prompt,
            api_name="/generate"
        )
        return result
    except Exception as e:
        return None

# 4. Video Editing Function (Stitching)
def edit_videos(v1_path, v2_path):
    if not v1_path or not v2_path:
        return None
    try:
        clip1 = VideoFileClip(v1_path)
        clip2 = VideoFileClip(v2_path)
        final_clip = concatenate_videoclips([clip1, clip2])
        out_path = "final_edited_video.mp4"
        final_clip.write_videofile(out_path, codec="libx264", audio_codec="aac")
        return out_path
    except Exception as e:
        return None

# Sinhala User Interface Setup with Rules
with gr.Blocks(theme=gr.themes.Soft()) as app:
    gr.Markdown("# 🚀 Ravidu AI Studio")
    gr.Markdown("ඡායාරූප, වීඩියෝ, AI Chat සහ Video Editing සියල්ල එකම තැනකින්.")
    
    with gr.Tab("💬 සිංහල Chat AI"):
        chat_input = gr.Textbox(label="ඔබේ ප්‍රශ්නය සිංහලෙන් ඇතුළත් කරන්න", placeholder="උදා: කෘත්‍රිම බුද්ධිය යනු කුමක්ද?")
        chat_btn = gr.Button("ප්‍රශ්නය යවන්න")
        chat_output = gr.Textbox(label="AI පිළිතුර", lines=5)
        chat_btn.click(chat_ai, inputs=chat_input, outputs=chat_output)

    with gr.Tab("🎨 Photo Generator"):
        p_input = gr.Textbox(label="Photo Prompt (English)", placeholder="A futuristic car on a neon highway in 4K...")
        p_btn = gr.Button("Photo එක හදන්න")
        p_output = gr.Image(label="නිර්මාණය වූ ඡායාරූපය")
        p_btn.click(generate_photo, inputs=p_input, outputs=p_output)

    with gr.Tab("🎬 Video Generator"):
        v_input = gr.Textbox(label="Video Prompt (English)", placeholder="A cinematic drone shot of mountains...")
        v_btn = gr.Button("Video එක හදන්න")
        v_output = gr.Video(label="නිර්මාණය වූ වීඩියෝව")
        v_btn.click(generate_video, inputs=v_input, outputs=v_output)

    with gr.Tab("✂️ Video Editor"):
        vid1 = gr.Video(label="පළමු Video එක Upload කරන්න")
        vid2 = gr.Video(label="දෙවැනි Video එක Upload කරන්න")
        edit_btn = gr.Button("Videos දෙක එකතු කරන්න (Join)")
        edit_output = gr.Video(label="Final Video එක")
        edit_btn.click(edit_videos, inputs=[vid1, vid2], outputs=edit_output)

    # App Rules / නීති-රීති කොටස
    gr.Markdown("""
    ---
    ### 📜 යෙදුමේ නීති-රීති (App Rules & Guidelines):
 2. **Deepfakes & Misuse:** ප්‍රසිද්ධ පුද්ගලයන්ගේ හෝ වෙනත් අයගේ නම් හා මුහුණු අවභාවිත කරමින් වැරදි සහගත ඡායාරූප/වීඩියෝ සෑදීම තහනම්ය.
    3. **Legal Use:** නීති විරෝධී හෝ ප්‍රචණ්ඩකාරී අදහස් ප්‍රවර්ධනය වන අයුරින් AI මෙවලම් භාවිත නොකරන්න.
    """)

app.launch()
