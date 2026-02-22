# yellow-sheders
yellow
/*
(configuration)
(option range float)
guiname = Intensitas Kuning
option name = yellow_intensity
minvalue = 0.0
maxvalue = 1.0
step amount = 0.05
default value = 0.25
(/configuration)

(option range float)
guiname = Peningkatan Kontras
option name = contrast_boost
minvalue = 1.0
maxvalue = 1.5
step amount = 0.05
default value = 1.1
(/configuration)

(option range float)
guiname = Peningkatan Kecerahan
option name = brightness_boost
minvalue = 0.9
maxvalue = 1.2
step amount = 0.05
default value = 1.0
(/configuration)
*/

void main()
{
    // Ambil parameter dari GUI Dolphin
    float yellow_intensity = get_option(yellow_intensity);
    float contrast = get_option(contrast_boost);
    float brightness = get_option(brightness_boost);
    
    // Ambil warna asli piksel game
    float4 original_color = sample();
    
    // Formula untuk efek kuning hangat (menyeimbangkan R, G, B)
    float3 tinted_rgb = original_color.rgb * float3(1.12, 1.08, 0.88);
    tinted_rgb = lerp(original_color.rgb, tinted_rgb, yellow_intensity);
    
    // Sesuaikan kontras dan kecerahan
    tinted_rgb = ((tinted_rgb - 0.5) * contrast) + 0.5;
    tinted_rgb *= brightness;
    
    // Batasi nilai warna agar tidak melebihi batas (0.0 - 1.0)
    tinted_rgb = clamp(tinted_rgb, 0.0, 1.0);
    
    // Keluarkan warna akhir
    set_output(float4(tinted_rgb, original_color.a));
}
