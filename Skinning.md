Update des matrices de bones pour le shader :
```c++

void skeleton_t::prepare_for_skinning()
{
	glm::mat4 to_skeleton_space_matrix = glm::identity<glm::mat4>();

	// Get bones matrices (root is first)
	for (size_t i = 0; i < m_bones.size(); i++)
	{
		bone_t& bone = m_bones[i];

		// Get parent root inverse to translate children to this space
		if (i == 0)
		{
			if(m_mesh_node)
				to_skeleton_space_matrix = glm::inverse(m_mesh_node->get_world_matrix());
		}

		m_bones_matrices[i] = to_skeleton_space_matrix * bone.get_node()->get_world_matrix() * m_bones_inverse_bind_matrices[i];
	}

	// Update buffer for shader
	OpenGL_driver_call(glNamedBufferData)(m_matrix_palette_id, m_bones_matrices.size() * sizeof(float) * 16, &m_bones_matrices.front(), GL_STREAM_DRAW);
}
```

Animation : 

```c++
void animation_t::update(float time_position)
{
     // update la set local avec de nouvelle valeur
     track.m_node->set_local_translation(t);
     track.m_node->set_local_scale(s);
     track.m_node->set_local_rotation(q);
}
```
Le shader :

```c++

#version 430 core

layout(location = 0) in vec3 in_position;
layout(location = 9) in vec4 in_bones_weights;
layout(location = 10) in vec4 in_bones_indices;

layout(std430, binding = 0) buffer skinning_skeleton_matrices
{
    mat4 skeleton_matrices[SKINNING_BONES_COUNT];
};

// Uniforms
uniform mat4 u_world_matrix;
uniform mat4 u_view_matrix;
uniform mat4 u_proj_matrix;

void main()
{
	vec4 vertex_i = vec4(in_position, 1.0);
	vec4 vertex_final  = vec4(0.0, 0.0, 0.0, 0.0);

	for(int i = 0; i < SKINNING_INFLUENCES_COUNT; ++i)
	{
		vec4 position_tmp = skeleton_matrices[int(in_bones_indices[i])] * vertex_i;
		vertex_final += position_tmp * in_bones_weights[i];
	}

	vertex_i = vec4(vertex_final.xyz, 1.0);

	mat4 world_view_proj = u_proj_matrix * u_view_matrix * u_world_matrix;
	gl_Position = world_view_proj * vertex_i;

}
```
